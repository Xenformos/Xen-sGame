import random

def rps_game():
    options = ["камень", "ножницы", "бумага"]
    print("--- Добро пожаловать в RPS v1.0 ---")
    
    user_choice = input("Выбирай (камень, ножницы, бумага): ").lower()
    if user_choice not in options:
        print("Ошибочка в слове, попробуй еще раз.")
        return

    ai_choice = random.choice(options)
    print(f"ИИ выбрал: {ai_choice}")

    if user_choice == ai_choice:
        print("Ничья!")
    elif (user_choice == "камень" and ai_choice == "ножницы") or \
         (user_choice == "ножницы" and ai_choice == "бумага") or \
         (user_choice == "бумага" and ai_choice == "камень"):
        print("Ты выиграл! 🎉")
    else:
        print("ИИ победил. Повезет в следующий раз!")

rps_game()
