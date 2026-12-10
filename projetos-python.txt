import time
import random
print("="*20)
print("SEJA BEM-VINDO AO JOGO DO JOKENPO")
print("="*20)
opcoes_maquina = ["Pedra", "Papel", "Tesoura"]
user = input("Voce deseja jogar?S/N ")
if user == "S":
    print("Ok, vamos começar!")
    opcoes_user = input("""Escolha uma das opções: (1) Pedra
    (2) Papel
    (3) Tesoura:\n """)
    user = int(opcoes_user)
    if user < 1 or user > 3:
        print("Opção inválida!")
    else:
        maquina = random.randint(1,3)
        print("Estou pensando...")
    time.sleep(5)
    print("A máquina escolheu {}".format(opcoes_maquina[maquina - 1]))
    if user == 1 and maquina == 3 or user == 2 and maquina == 1 or user == 3 and maquina == 2:
        print("Voce ganhou, PARABÉNS")
    elif user == 1 and maquina == 2 or user == 2 and maquina == 3 or user == 3 and maquina == 1:
        print("Voce perdeu, HAHAHAHA")
    else:
        print("Voces empataram")
elif user == "N":
    print("Ok, tenha um bom dia!")
else:
    print("Comando não identificado, tente novamente!")
