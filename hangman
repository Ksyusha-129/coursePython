import random

def guess_word(word_list):
    return random.choice(word_list).lower()
  
def play(word):
    word_completion = '_' * len(word)  # строка, содержащая символы _ на каждую букву задуманного слова
    guessed = False                    # сигнальная метка
    guessed_letters = []               # список уже названных букв
    guessed_words = []                 # список уже названных слов
    tries = 6                          # количество попыток
    while guessed == False:
        if tries > 0:
            print(display_hangman(tries))
            print(word_completion)
        elif word_completion.isalpha():
            print("Поздравляем! Вы угадали слово! Хотите сыграть еще раз?")
            if input().lower() == 'нет':
                guessed = True
                continue
            else:
                guessed = False
                tries = 6
                word_completion = '_' * len(word)
                continue
        else:
            print("Вы исчерпали попытки, хотите сыграть еще раз?")
            if input().lower() == 'нет':
                guessed = True
                continue
            else:
                guessed = False
                tries = 6
                word_completion = '_' * len(word)
                continue
        print("Введите букву или слово")
        guess_word1 = input().lower()
        if guess_word1.isalpha() and ((len(guess_word1) == 1) or len(guess_word1) == len(word)):
            if guess_word1 in guessed_letters:
                print("Буква уже была названа!")
                continue
            elif guess_word1 in guessed_words:
                print("Данное слово уже было!")
                continue
            else:
                if len(guess_word1) == len(word):
                        if guess_word1 == word:
                            print("Поздравляем! Вы угадали слово!")
                            break
                        else:
                            guessed_words.append(guess_word1)
                            tries -= 1
                            continue
                elif len(guess_word1) == 1:
                    for i in range(len(word)):
                        if guess_word1 in word[i]:
                            word_completion = word_completion[:i] + guess_word1 + word_completion[i+1:]       
        else:
            print("Вводить можно только буквы или слово, количество букв которого равно количеству '_'")
            continue
        tries -= 1
        print(f"Осталось попыток: {tries}")
        
# функция получения текущего состояния
def display_hangman(tries):
    stages = [  # финальное состояние: голова, торс, обе руки, обе ноги
                '''
                   --------
                   |      |
                   |      O
                   |     \\|/
                   |      |
                   |     / \\
                   -
                ''',
                # голова, торс, обе руки, одна нога
                '''
                   --------
                   |      |
                   |      O
                   |     \\|/
                   |      |
                   |     / 
                   -
                ''',
                # голова, торс, обе руки
                '''
                   --------
                   |      |
                   |      O
                   |     \\|/
                   |      |
                   |      
                   -
                ''',
                # голова, торс и одна рука
                '''
                   --------
                   |      |
                   |      O
                   |     \\|
                   |      |
                   |     
                   -
                ''',
                # голова и торс
                '''
                   --------
                   |      |
                   |      O
                   |      |
                   |      |
                   |     
                   -
                ''',
                # голова
                '''
                   --------
                   |      |
                   |      O
                   |    
                   |      
                   |     
                   -
                ''',
                # начальное состояние
                '''
                   --------
                   |      |
                   |      
                   |    
                   |      
                   |     
                   -
                '''
    ]
    return stages[tries]
  
word_list = ['привет', 'собака', 'кот' ] #список слов, из которого выбирается случайное
tries = 0
print("Добро пожаловать в угадайку!")
play(guess_word(word_list))
