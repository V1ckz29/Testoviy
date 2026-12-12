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
player_one_id = None
player_two_id = None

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

def check_snowman(points):
    left_hand = points[9][0] > points[7][0]
    right_hand = points[10][0] < points[8][0]
    shoulder_width = abs(points[5][0] - points[6][0])
    left_hand_height = (abs(points[9][1] - points[5][1]) < shoulder_width * 0.8)
    right_hand_height = (abs(points[10][1] - points[6][1]) < shoulder_width * 0.8)

    return left_hand and right_hand and left_hand_height and right_hand_height

def check_snowman_movement(points, stage):
    shoulder_width = abs(points[5][0] - points[6][0])

    if shoulder_width < 10:
        return stage, False

    hands_down = (points[9][1] > points[5][1] + shoulder_width * 0.6 and points[10][1] > points[6][1] + shoulder_width * 0.6)

    if hands_down:
        return 0, False
    if stage == 3:
        return stage, False

    if not check_snowman(points):
        return stage, False

    hips_x = (points[11][0] + points[12][0]) / 2
    ankles_x = (points[15][0] + points[16][0]) / 2
    difference = hips_x - ankles_x
    limit = shoulder_width * 0.15

    if stage == 0:
        if difference < -limit:
            stage = 1
        elif difference > limit:
            stage = 2

    elif stage == 1:
        if difference > limit:
            stage = 3
            return stage, True

    elif stage == 2:
        if difference < -limit:
            stage = 3
            return stage, True

    return stage, False

def check_elf(points, person_conf, stage):
    shoulder_width = abs(points[5][0] - points[6][0])

    if shoulder_width == 0:
        return stage, False

    left_wrist = (abs(points[9][0] - points[3][0]) < shoulder_width * 0.5 and abs(points[9][1] - points[3][1]) < shoulder_width * 0.5)
    right_wrist = (abs(points[10][0] - points[4][0]) < shoulder_width * 0.5 and abs(points[10][1] - points[4][1]) < shoulder_width * 0.5)
    turn = (person_conf[0] < 0.3 and person_conf[5] > 0.5 and person_conf[6] > 0.5)

    if stage == 0:
        if left_wrist and right_wrist:
            stage = 1

    elif stage == 1:
        if turn:
            stage = 2
            return stage, True

    elif stage == 2:
        if person_conf[0] > 0.5 and not left_wrist and not right_wrist:
            stage = 0

    return stage, False

def check_deer(points, stage):
    nose = points[0]
    left_wrist = points[9]
    right_wrist = points[10]
    shoulder_width = abs(points[5][0] - points[6][0])

    if shoulder_width == 0:
        return stage, False

    left_touch = (abs(left_wrist[0] - nose[0]) < shoulder_width * 0.4 and abs(left_wrist[1] - nose[1]) < shoulder_width * 0.4)
    right_touch = (abs(right_wrist[0] - nose[0]) < shoulder_width * 0.4 and abs(right_wrist[1] - nose[1]) < shoulder_width * 0.4)
    horns = (left_wrist[1] < nose[1] and right_wrist[1] < nose[1] and min(left_wrist[0], right_wrist[0]) < nose[0] and max(left_wrist[0], right_wrist[0]) > nose[0])

    if stage == 0:
        if left_touch or right_touch:
            stage = 1

    elif stage == 1:
        if horns:
            stage = 2
            return stage, True

    elif stage == 2:
        if left_wrist[1] > points[5][1] and right_wrist[1] > points[6][1]:
            stage = 0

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
victory_image = pygame.transform.scale(victory_image, (960, 480))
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
    frame = cv2.flip(frame, 1)

    if not success:
        break

    results = model.track(frame, persist=True, max_det=2, verbose=False)
    annotated_frame = results[0].plot(labels=False)

    if (results[0].boxes.id is not None and results[0].keypoints is not None):
        track_ids = results[0].boxes.id.int().cpu().tolist()
        keypoints = results[0].keypoints.xy.cpu().numpy()
        confidences = results[0].keypoints.conf

        if confidences is not None:
            confidences = confidences.cpu().numpy()

        if started and player_one_id is None and len(track_ids) == 2:
            centers = results[0].boxes.xywh[:, 0].cpu().numpy()

            if centers[0] < centers[1]:
                player_one_id = track_ids[0]
                player_two_id = track_ids[1]
            else:
                player_one_id = track_ids[1]
                player_two_id = track_ids[0]

        for i, (track_id, person_kpts) in enumerate(zip(track_ids, keypoints)):
            if not started:
                continue

            if track_id == player_one_id:
                player_name = "Player 1"

            elif track_id == player_two_id:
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
                person_conf = None

            if track_id == player_one_id:
                snowman = check_snowman(person_kpts)
                player_one_snowman_stage, snowman_done = check_snowman_movement(person_kpts, player_one_snowman_stage)
                if snowman_done:
                    player_one_score += 1
                player_one_deer_stage, deer_done = check_deer(person_kpts, player_one_deer_stage)
                elf_done = False

                if person_conf is not None:
                    player_one_elf_stage, elf_done = check_elf(person_kpts, person_conf, player_one_elf_stage)
                if deer_done:
                    player_one_score += 5
                elif elf_done:
                    player_one_score += 3

            elif track_id == player_two_id:
                snowman = check_snowman(person_kpts)
                player_two_snowman_stage, snowman_done = check_snowman_movement(person_kpts, player_two_snowman_stage)
                if snowman_done:
                    player_two_score += 1

                player_two_deer_stage, deer_done = check_deer(person_kpts, player_two_deer_stage)
                elf_done = False

                if person_conf is not None:
                    player_two_elf_stage, elf_done = check_elf(person_kpts, person_conf, player_two_elf_stage)
                if deer_done:
                    player_two_score += 5
                elif elf_done:
                    player_two_score += 3

        if player_one_score==presents_level or player_two_score==presents_level:
            player_one_all_score += player_one_score
            player_two_all_score += player_two_score
            level += 1
            player_one_score = 0
            player_two_score = 0
            player_one_snowman_stage = 0
            player_two_snowman_stage = 0
            player_one_deer_stage = 0
            player_two_deer_stage = 0
            player_one_elf_stage = 0
            player_two_elf_stage = 0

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
        rules_text_3 = font.render("ему доставить подарки. Для этого изобразите ", True, (255, 255, 255))
        rules_text_4 = font.render("снеговика, эльфа или оленя, как на картинке.", True, (255, 255, 255))
        rules_text_5 = font.render("Наверху - число подарков, которые вы должны", True, (255, 255, 255))
        rules_text_6 = font.render("доставить. За изображение каждого помощника", True, (255, 255, 255))
        rules_text_7 = font.render("начисляется соответствующее число баллов.", True, (255, 255, 255))
        rules_text_8 = font.render("Кто доставит подарки быстрее - выигрывает.", True, (255, 255, 255))
        rules_text_9 = font.render("Чтобы начать, нажмите пробел.", True, (255, 255, 255))
        rules_text_10 = font.render("Всего 6 уровней. Удачи!", True, (255, 255, 255))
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
    player_one_text = font.render(f"Player 1: {player_one_score}", True, (255, 255, 255))
    player_two_text = font.render(f"Player 2: {player_two_score}", True, (255, 255, 255))
    screen.blit(level_text, (20, 15))
    screen.blit(presents_text, (300, 15))
    screen.blit(player_one_text, (20, 65))
    screen.blit(player_two_text, (500, 65))
    pygame.display.flip()
    clock.tick(30)

cap.release()
pygame.quit()
