import pygame
import random
import sys

# Inicialização
pygame.init()

# Configurações da tela
largura = 600
altura = 400
tela = pygame.display.set_mode((largura, altura))
pygame.display.set_caption("Jogo da Cobrinha")

# Cores
preto = (0, 0, 0)
branco = (255, 255, 255)
verde = (0, 255, 0)
vermelho = (255, 0, 0)

# Relógio
clock = pygame.time.Clock()
velocidade = 15

# Tamanho do bloco
tamanho_bloco = 20

# Fonte
fonte = pygame.font.SysFont("arial", 25)

def pontuacao(pontos):
    valor = fonte.render(f"Pontos: {pontos}", True, branco)
    tela.blit(valor, [10, 10])

def cobra(tamanho_bloco, lista_cobra):
    for x in lista_cobra:
        pygame.draw.rect(tela, verde, [x[0], x[1], tamanho_bloco, tamanho_bloco])

def mensagem(msg, cor):
    texto = fonte.render(msg, True, cor)
    tela.blit(texto, [largura / 6, altura / 3])

def jogo():
    fim_jogo = False
    game_over = False

    x = largura / 2
    y = altura / 2

    x_mudanca = 0
    y_mudanca = 0

    lista_cobra = []
    comprimento_cobra = 1

    comida_x = round(random.randrange(0, largura - tamanho_bloco) / 20) * 20
    comida_y = round(random.randrange(0, altura - tamanho_bloco) / 20) * 20

    while not fim_jogo:

        while game_over:
            tela.fill(preto)
            mensagem("Game Over! Pressione C para continuar ou Q para sair", vermelho)
            pontuacao(comprimento_cobra - 1)
            pygame.display.update()

            for evento in pygame.event.get():
                if evento.type == pygame.KEYDOWN:
                    if evento.key == pygame.K_q:
                        fim_jogo = True
                        game_over = False
                    if evento.key == pygame.K_c:
                        jogo()

        for evento in pygame.event.get():
            if evento.type == pygame.QUIT:
                fim_jogo = True
            elif evento.type == pygame.KEYDOWN:
                if evento.key == pygame.K_LEFT:
                    x_mudanca = -tamanho_bloco
                    y_mudanca = 0
                elif evento.key == pygame.K_RIGHT:
                    x_mudanca = tamanho_bloco
                    y_mudanca = 0
                elif evento.key == pygame.K_UP:
                    y_mudanca = -tamanho_bloco
                    x_mudanca = 0
                elif evento.key == pygame.K_DOWN:
                    y_mudanca = tamanho_bloco
                    x_mudanca = 0

        if x >= largura or x < 0 or y >= altura or y < 0:
            game_over = True

        x += x_mudanca
        y += y_mudanca
        tela.fill(preto)
        pygame.draw.rect(tela, vermelho, [comida_x, comida_y, tamanho_bloco, tamanho_bloco])
        cabeca_cobra = [x, y]
        lista_cobra.append(cabeca_cobra)
        if len(lista_cobra) > comprimento_cobra:
            del lista_cobra[0]

        for parte in lista_cobra[:-1]:
            if parte == cabeca_cobra:
                game_over = True

        cobra(tamanho_bloco, lista_cobra)
        pontuacao(comprimento_cobra - 1)

        pygame.display.update()

        if x == comida_x and y == comida_y:
            comida_x = round(random.randrange(0, largura - tamanho_bloco) / 20) * 20
            comida_y = round(random.randrange(0, altura - tamanho_bloco) / 20) * 20
            comprimento_cobra += 1

        clock.tick(velocidade)

    pygame.quit()
    sys.exit()

jogo()
