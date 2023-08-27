import random

def randomize():
    gen_num = random.randint(1, 100)
    flag = False
    num = int(input('Угадайте число от 1 до 100: '))
    while flag == False:
        if num == gen_num:
            print('Вы угадали, поздравляем!')
            flag = True
            break
        elif num > gen_num:
            print('Слишком много, попробуйте еще раз!')
            num = int(input('Введите число от 1 до 100: '))
            print()
        elif num < gen_num:
            print('Слишком мало, попробуйте еще раз')
            num = int(input('Введите число от 1 до 100: '))
        else:
            print()
        
     
while True:
    randomize()
    answer = input('Хотите еще раз сыграть? (Да/Нет)')

    if answer.lower()=='да':
     continue
    elif answer.lower()=='нет':
        break
    else:
        print('Вы ввели нечитаемое сообщение. Игра будет перезапущена...')            