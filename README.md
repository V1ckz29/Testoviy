import cv2
from ultralytics import YOLO
import random
import pygame

# --- ПЕРЕМЕННЫЕ ---

presents = [random.randint(1, 50) for _ in range(6)]
player_one_score = 0
player_two_score = 0
player_one_all_score = 0
player_two_all_score = 0
level = 0
presents_level = presents[level]
player_one_snowman_stage = 0
player_two_snowman_stage = 0
player_one_deer_stage = 0
player_two_deer_stage = 0
player_one_elf_stage = 0
player_two_elf_stage = 0
player_one_id = 1
player_two_id = 2

# --- ФУНКЦИИ ---

def load_image(name, colorkey=None):
    fullname = "images_new/" + name
    try:
        image = pygame.image.load(fullname)
    except pygame.error as message:
        print("Cannot load image:", name)
        raise SystemExit(message)
    image = image.convert_alpha()
    if colorkey is not None:
        if colorkey == -1:
            colorkey = image.get_at((0, 0))
        image.set_colorkey(colorkey)

    return image

def music_play():
    try:
        pygame.mixer.music.load("sounds_new/All I Want For Christmas Is You.mp3")
        pygame.mixer.music.play(-1)
        pygame.mixer.music.set_volume(0.08)
    except:
        print("Музыка не найдена")

def check_snowman(points, person_conf):
    if min(person_conf[5], person_conf[6], person_conf[11], person_conf[12]) < 0.3:
        return False
    
    shoulder_width = abs(points[5][0] - points[6][0])
    if shoulder_width < 10:
        return False

    if min(person_conf[9], person_conf[10]) >= 0.3:
        if points[9][1] < points[5][1] and points[10][1] < points[6][1]:
            return False
    return True

def check_snowman_movement(points, person_conf, stage):
    if not check_snowman(points, person_conf):
        return stage, False

    shoulders_x = (points[5][0] + points[6][0]) / 2
    shoulders_y = (points[5][1] + points[6][1]) / 2
    hips_x = (points[11][0] + points[12][0]) / 2
    hips_y = (points[11][1] + points[12][1]) / 2
    difference = shoulders_x - hips_x
    body_height = abs(hips_y - shoulders_y)
    if body_height < 10:
        return stage, False

    limit = body_height * 0.15
    if difference < -limit:
        if stage == 2:
            return 1, True
        stage = 1
    elif difference > limit:
        if stage == 1:
            return 2, True
        stage = 2

    return stage, False

def check_elf(points, person_conf, stage):
    shoulder_width = abs(points[5][0] - points[6][0])
    hands_down = (min(person_conf[5], person_conf[6], person_conf[9], person_conf[10]) >= 0.3 and points[9][1] > points[5][1] and points[10][1] > points[6][1])
    face_hidden = person_conf[0] < 0.3 and person_conf[1] < 0.35 and person_conf[2] < 0.35
    shoulder_visible = person_conf[5] > 0.3 or person_conf[6] > 0.3
    back = (min(person_conf[5], person_conf[6]) >= 0.3 and points[5][0] < points[6][0] - 10)
    turn = back or (face_hidden and shoulder_visible)

    if stage == 0:
        if shoulder_width < 10 or min(person_conf[0], person_conf[5], person_conf[6], person_conf[9], person_conf[10]) < 0.3:
            return stage, False

        left_wrist = (shoulder_width * 0.25 < points[9][0] - points[0][0] < shoulder_width * 0.8 and -shoulder_width * 0.25 < points[9][1] - points[0][1] < shoulder_width * 0.4)
        right_wrist = (shoulder_width * 0.25 < points[0][0] - points[10][0] < shoulder_width * 0.8 and -shoulder_width * 0.25 < points[10][1] - points[0][1] < shoulder_width * 0.4)

        if left_wrist and right_wrist and not turn:
            stage = 1
    elif stage == 1:
        if back or (turn and not hands_down):
            return 2, True
        if hands_down:
            return 0, False
    elif stage == 2:
        if hands_down:
            stage = 0

    return stage, False

def check_deer(points, person_conf, stage):
    if min(person_conf[5], person_conf[6]) < 0.3:
        return stage, False

    nose = points[0]
    left_wrist = points[9]
    right_wrist = points[10]
    shoulder_width = abs(points[5][0] - points[6][0])
    if shoulder_width < 10:
        return stage, False

    if min(person_conf[9], person_conf[10]) >= 0.3:
        if left_wrist[1] > points[5][1] and right_wrist[1] > points[6][1]:
            return 0, False
        
    if person_conf[0] < 0.3:
        if min(person_conf[1], person_conf[2]) < 0.3:
            return stage, False
        nose = ((points[1][0] + points[2][0]) / 2, (points[1][1] + points[2][1]) / 2 + shoulder_width * 0.15)

    left_touch = (person_conf[9] >= 0.3 and abs(left_wrist[0] - nose[0]) < shoulder_width * 0.4 and abs(left_wrist[1] - nose[1]) < shoulder_width * 0.4)
    right_touch = (person_conf[10] >= 0.3 and abs(right_wrist[0] - nose[0]) < shoulder_width * 0.4 and abs(right_wrist[1] - nose[1]) < shoulder_width * 0.4)
    hands_near_ears = (min(person_conf[9], person_conf[10]) >= 0.3 and left_wrist[0] > nose[0] + shoulder_width * 0.25 and right_wrist[0] < nose[0] - shoulder_width * 0.25 and -shoulder_width * 0.25 < left_wrist[1] - nose[1] < shoulder_width * 0.4 and -shoulder_width * 0.25 < right_wrist[1] - nose[1] < shoulder_width * 0.4)
    horns = (min(person_conf[9], person_conf[10]) >= 0.3 and left_wrist[1] < nose[1] - shoulder_width * 0.25 and right_wrist[1] < nose[1] - shoulder_width * 0.25 and min(left_wrist[0], right_wrist[0]) < nose[0] - shoulder_width * 0.15 and max(left_wrist[0], right_wrist[0]) > nose[0] + shoulder_width * 0.15)

    if stage == 0 or stage == 2:
        if (left_touch or right_touch) and not hands_near_ears and not horns:
            stage = 1
    elif stage == 1:
        if horns:
            return 2, True

    return stage, False

# --- PYGAME ---

pygame.init()
screen = pygame.display.set_mode((960, 720))
pygame.display.set_caption("Помощники Деда Мороза")
clock = pygame.time.Clock()
font = pygame.font.Font("font/DejaVuSans.ttf", 21)
big_font = pygame.font.Font("font/DejaVuSans.ttf", 25)
snowflake_image = load_image("snowflake.png")
snowflake_image = pygame.transform.scale(snowflake_image, (100, 100))
victory_image = load_image("victory.png")
victory_image = pygame.transform.scale(victory_image, (960, 600))
candle_image = load_image("candles.png")
candle_image = pygame.transform.scale(candle_image, (300, 150))
snowman_image = load_image("snowman.png")
snowman_image = pygame.transform.scale(snowman_image, (200, 200))
elf_image = load_image("elf.png")
elf_image = pygame.transform.scale(elf_image, (200, 200))
deer_image = load_image("deer.png")
deer_image = pygame.transform.scale(deer_image, (200, 200))
rules_image = load_image("rules_image.png")
rules_image = pygame.transform.scale(rules_image, (400, 333))

# --- YOLO ---

model = YOLO("yolo11n-pose.pt")
cap = cv2.VideoCapture(0)
running = True
started = False
winning_player = None

# --- ОСНОВНОЙ ИГРОВОЙ ЦИКЛ ---

while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_ESCAPE:
                running = False
            if event.key == pygame.K_SPACE and not started:
                music_play()
                started = True

    if not running:
        break

    success, frame = cap.read()
    if not success:
        break

    frame = cv2.flip(frame, 1)
    results = model(frame, max_det=2, verbose=False)
    annotated_frame = results[0].plot(labels=False)

    if len(results[0].boxes) == 2 and results[0].keypoints is not None:
        keypoints = results[0].keypoints.xy.cpu().numpy()
        confidences = results[0].keypoints.conf

        if confidences is not None:
            confidences = confidences.cpu().numpy()

        centers = results[0].boxes.xywh[:, 0].cpu().numpy()
        for i, person_kpts in enumerate(keypoints):
            if centers[0] == centers[1]:
                continue
            if not started or level >= len(presents):
                continue

            if centers[i] < centers[1 - i]:
                player_id = player_one_id
            else:
                player_id = player_two_id

            if player_id == player_one_id:
                player_name = "Player 1"
            elif player_id == player_two_id:
                player_name = "Player 2"
            else:
                continue

            box = results[0].boxes.xyxy[i].cpu().numpy()
            x = int(box[0])
            y = int(box[1])
            cv2.putText(annotated_frame, player_name, (x, max(25, y - 10)), cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0, 255, 0), 2)
            if confidences is not None:
                person_conf = confidences[i]
            else:
                continue

            if player_id == player_one_id:
                player_one_deer_stage, deer_done = check_deer(person_kpts, person_conf, player_one_deer_stage)
                player_one_elf_stage, elf_done = check_elf(person_kpts, person_conf, player_one_elf_stage)
                player_one_snowman_stage, snowman_done = check_snowman_movement(person_kpts, person_conf, player_one_snowman_stage)

                if deer_done and player_one_score + 5 <= presents_level:
                    player_one_score += 5
                    player_one_snowman_stage = 0
                    if player_one_elf_stage == 1:
                        player_one_elf_stage = 0
                elif elf_done and player_one_score + 3 <= presents_level:
                    player_one_score += 3
                    player_one_snowman_stage = 0
                    if player_one_deer_stage == 1:
                        player_one_deer_stage = 0
                elif snowman_done and player_one_score + 1 <= presents_level:
                    player_one_score += 1
                    if player_one_deer_stage == 1:
                        player_one_deer_stage = 0
                    if player_one_elf_stage == 1:
                        player_one_elf_stage = 0
                elif deer_done or elf_done or snowman_done:
                    print(player_name, "Too many presents. Left:", presents_level - player_one_score)

            elif player_id == player_two_id:
                player_two_deer_stage, deer_done = check_deer(person_kpts, person_conf, player_two_deer_stage)
                player_two_elf_stage, elf_done = check_elf(person_kpts, person_conf, player_two_elf_stage)
                player_two_snowman_stage, snowman_done = check_snowman_movement(person_kpts, person_conf, player_two_snowman_stage)

                if deer_done and player_two_score + 5 <= presents_level:
                    player_two_score += 5
                    player_two_snowman_stage = 0
                    if player_two_elf_stage == 1:
                        player_two_elf_stage = 0
                elif elf_done and player_two_score + 3 <= presents_level:
                    player_two_score += 3
                    player_two_snowman_stage = 0
                    if player_two_deer_stage == 1:
                        player_two_deer_stage = 0
                elif snowman_done and player_two_score + 1 <= presents_level:
                    player_two_score += 1
                    if player_two_deer_stage == 1:
                        player_two_deer_stage = 0
                    if player_two_elf_stage == 1:
                        player_two_elf_stage = 0
                elif deer_done or elf_done or snowman_done:
                    print(player_name, "Too many presents. Left:", presents_level - player_two_score)

        if started and level < len(presents) and (player_one_score == presents_level or player_two_score == presents_level):
            print("Level finished:", level + 1, player_one_score, player_two_score)
            player_one_all_score += player_one_score
            player_two_all_score += player_two_score
            level += 1
            player_one_score = 0
            player_two_score = 0

            if level < len(presents):
                presents_level = presents[level]
            else:
                if player_one_all_score > player_two_all_score:
                    winning_player = player_one_id
                elif player_two_all_score > player_one_all_score:
                    winning_player = player_two_id
                else:
                    winning_player = None

    # --- ПЕРЕДАЧА КАДРА В PYGAME ---

    rgb_frame = cv2.cvtColor(annotated_frame, cv2.COLOR_BGR2RGB)
    height, width = rgb_frame.shape[:2]
    camera_surface = pygame.image.fromstring(rgb_frame.tobytes(), (width, height), "RGB")
    camera_surface = pygame.transform.scale(camera_surface, (960, 600))

    # --- ОТРИСОВКА ---

    screen.fill((20, 45, 70))
    screen.blit(camera_surface, (0, 120))
    if started == False:
        rules_rect = pygame.Rect(180, 150, 600, 580)
        pygame.draw.rect(screen, 'dark blue', rules_rect)
        rules_text = font.render("Привет! Вы - помощники Деда Мороза.", True, (255, 255, 255))
        rules_text_2 = font.render("Он постоянно занят, поэтому вы должны помочь", True, (255, 255, 255))
        rules_text_3 = font.render("ему доставить подарки. Для этого изобразите", True, (255, 255, 255))
        rules_text_4 = font.render("снеговика, эльфа или оленя, как на картинке.", True, (255, 255, 255))
        rules_text_5 = font.render("Наверху - число подарков, которые вы должны", True, (255, 255, 255))
        rules_text_6 = font.render("доставить. За изображение каждого помощника", True, (255, 255, 255))
        rules_text_7 = font.render("начисляется соответствующее число баллов. Кто", True, (255, 255, 255))
        rules_text_8 = font.render("наберёт за все уровни больше баллов - выиграл.", True, (255, 255, 255))
        rules_text_9 = font.render("Чтобы начать, нажмите пробел.", True, (255, 255, 255))
        rules_text_10 = font.render("Всего 6 уровней. Играем в парах. Удачи!", True, (255, 255, 255))
        screen.blit(rules_text, (200, 170))
        screen.blit(rules_text_2, (200, 190))
        screen.blit(rules_text_3, (200, 210))
        screen.blit(rules_text_4, (200, 230))
        screen.blit(rules_text_5, (200, 250))
        screen.blit(rules_text_6, (200, 270))
        screen.blit(rules_text_7, (200, 290))
        screen.blit(rules_text_8, (200, 310))
        screen.blit(rules_text_9, (200, 330))
        screen.blit(rules_text_10, (200, 350))
        screen.blit(rules_image, (280, 390))
    else:
        if level >= len(presents):
            screen.blit(victory_image, (0, 120))
            if winning_player == player_one_id:
                win_text = big_font.render("Победа! Победитель - Player 1", True, (255, 0, 0))
            elif winning_player == player_two_id:
                win_text = big_font.render("Победа! Победитель - Player 2", True, (255, 0, 0))
            elif winning_player == None:
                win_text = big_font.render("Ничья!", True, (255, 0, 0))
            screen.blit(win_text, (300, 300))
        else:
            for i in range(6):
                screen.blit(snowflake_image, (0, 20+(100*(i+1))))
            for i in range(6):
                screen.blit(snowflake_image, (870, 20+(100*(i+1))))
            screen.blit(candle_image, (110, 570))
            screen.blit(snowman_image, (490, 520))
            screen.blit(deer_image, (350, 520))
            screen.blit(elf_image, (680, 520))

    level_text = font.render(f"Level: {min(level + 1, len(presents))} / 6", True, (255, 255, 255))
    presents_text = font.render(f"Presents: {presents_level}", True, (255, 255, 255))
    player_one_text = font.render(f"Player 1: {player_one_score} / {presents_level}  Total: {player_one_all_score + player_one_score}", True, (255, 255, 255))
    player_two_text = font.render(f"Player 2: {player_two_score} / {presents_level}  Total: {player_two_all_score + player_two_score}", True, (255, 255, 255))
    if level >= len(presents):
        player_one_text = font.render(f"Player 1: {player_one_all_score}", True, (255, 255, 255))
        player_two_text = font.render(f"Player 2: {player_two_all_score}", True, (255, 255, 255))
    screen.blit(level_text, (20, 15))
    screen.blit(presents_text, (300, 15))
    screen.blit(player_one_text, (20, 65))
    screen.blit(player_two_text, (500, 65))
    pygame.display.flip()
    clock.tick(30)

cap.release()
pygame.quit()
