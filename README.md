# FingerFighters
Projeto de AOC

Apresentação:
Nós somos os criadores do jogo FingerFighters, um jogo de assembly onde você tem que usar os dedos em sua mão para atacar as mãos dos oponentes, deixando suas mãos intactas e eliminando às deles para, ao final, ser o último jogador de pé.
Somos compostos por: André Miléo, Enrico Pirillo, Felipe Yuta, Patricio Souza, e Victor Anunciato


Como Executar:
1°: Baixe os arquivos desse repositório através de um git clone na pasta desejada de sua máquina.
2°: Baixe e instale o emulador MARS através de sua página oficial, cujo link está aqui: https://dpetersanderson.github.io/
3°: Dentro do MARS, abra o arquivo "main.asm" desse repositório
4°: Na barra superior do MARS, encontre e dê hover na aba "Tools" (ou "Ferramentas")
5°: No menu que então aparece, selecione Bitmap Display
6°: Configure os valores do Bitmap da seguinte maneira:
Unit Width: 8
Unit Height: 8
Display Width: 256
Display Height: 256
Base adress for display: 0x10040000 (heap)
7°: Aperte o botão "Connect to MIPS"
8°: Clique no botão de "Assemble" (uma chavinha phillips na barra de cima)
9°: Clique na seta verde para rodar o programa.
10°: Digite os comandos especificados no terminal para realizar ações no jogo.


Organização do código:
O código tem como principal estrutura de dado utilizada um vetor, sendo que este vetor é a estrutura que segura os dados das mãos de todos os jogadores.
Cada jogador possui até 5 dedos em cada uma de suas 2 mãos. Assim, cada posição no vetor representa um inteiro, sendo que cada par de inteiros adjacentes
são referentes às duas mãos de um jogador (Por exemplo, se o vetor tem 4 posições, então a ordem fica: 0- Mão esq do primeiro; 1- Mão dir do primeiro;
2- Mão esq do segundo, 3- Mão dir do segundo).
O jogo funciona principalmente através de um loop (mainloop) que primeiro checa as mãos do player atual (checkIfSkip), pulando caso estejam ambas vazias, depois imprime as mãos do jogador atual e pede para ele ou atacar ou dividir dedos.
Caso ataque, ele deve selecionar a mão que usará, o player alvo, e a mão alvo. O sistema então valida se o ataque é permitido e atualiza os valores da mão do oponente alvo.
Caso divida, tem que escolher quantos dedos ficarão na mão esquerda (e o resto fica na direita). Após realizar sua ação, o player passa de turno, o medidor de turnos aumenta, o loop volta para o início e o bitmap é atualizado.
O bitmap é construído assim que o jogo inicia e após cada movimento de jogador, sendo que as mãos são representadas por matrizes, as quais, em si, são um conjunto de linhas em que cada espaço é ocupado por um código hex referente à cor necessária para um dado pixel da tela. A cada refresh, a seção da tela de cada jogador é atualizada, mantendo os dedos sincronizados com o código.
Alguns dos principais procedimentos utilizados foram o mainloop, atualizar_tela, calc_mao, atacar, e dividir e checkIfSkip. Muitos desses trechos de código funcionam como funções, e, portanto, foi necessário utilizar armazenamento em pilha em cada uma delas para o funcionamento correto do código. Nosso código conta com 662 linhas, sendo cerca de 525 linhas de instruções do MIPS.


TESTES:
  Funcionamento normal:
    Caso de teste: Escolher um alvo que não tem ambas mãos zeradas, usando uma mão não-zerada, para atacar uma mão não-zerada.
    Funcionamento esperado: O alvo recebe acréscimo na mão equivalente à contagem de dedos, e a mão fica com (dedos prévios + acréscimo) mod 5 dedos.
    Exemplo obtido: Mão de 3 dedos ataca mão de 4 dedos: Oponente fica com mão de 2 (7 mod 5) dedos.
    
  Entrada inválida:
    Caso de teste: Escolher um alvo que tem ambas as mãos zeradas, usando uma mão não-zerada, para atacar uma mão zerada.
    Funcionamento esperado: O jogo não permite atacar mãos zeradas
    Exemplo obtido: Mão de 3 dedos tenta atacar mão zerada, em um jogo de duas pessoas. Ao chegar na etapa de "Jogador alvo: [0, 1], o console imprime "Escolha outro jogador para atacar" e reinicia o processo de escolha.

  Situação limite: (não temos certeza se existe algo do tipo em nosso jogo, mas esse é o mais próximo)
    Caso de teste: Escolher um número acima de 4 como número de jogadores.
    Funcionamento esperado: O jogo não permite que o jogo inicie com mais que 4 jogadores.
    Exemplo obtido: Console recebe "5" como número de jogadores em "Digite o numero de jogadores (2 a 4)", porém o jogo volta para antes da escolha e pede "Digite o numero de jogadores (2 a 4)" de novo, infinitamente, até receber um valor dentro do intervalo especificado.


Vídeo: https://drive.google.com/file/d/1kXefdLG2q_uAAvcuq7tIEEqqOdBJwjth/view?usp=drive_link

Participação dos integrantes:

  André Miléo: Código planta em C e organização geral do projeto, código de checagem de vitória, código de verificação e pulo de jogadores mortos, parte dos códigos de loop principal de gameplay, código de vitória, fazer o README
  
  Enrico Pirillo: Todos os códigos de detecção de movimento impróprio (própria mão, mão zerada, jogador morto, etc.), código de divisão dos dedos.
  Felipe Yuta: Refatoração de código e bugfixes numerosos.
  
  Patricio Souza: Toda a parte visual de bitmap do código, incluindo as matrizes de posição de cores dos pixels, a rotação das mãos dos players, a atualização dos pixels da tela, etc.
  
  Victor Anuciato: Maior parte do código principal de gameplay e de iniciazalização, incluindo alocação de vetor, ataque entre jogadores, passagem de turno, e aritmética de contagem dos dedos.

Uso de IA: Foram usados ChatGPT e Gemini. Foram, em sua maioria, usados para consulta. Certos trechos de código foram gerados pela IA dentro de prompts no contexto do projeto, sendo que estes trechos foram revisados pelos integrantes para conferir a integridade do código. Muitas vezes, foram necessários ajustes para que o código desempenhasse corretamente. Um grande uso foi, em tempos de desorganização do código no Github, fazer a junção deles propriamente. Ainda foram necessários ajustes.
As fontes de consulta ordinárias usadas para conferir código de IA e também para a primária construção do código foram a tabela de referência MIPS disponibilizada no classroom, aulas anteriores, mensagens de erro do MARS, o canal do youtube de Amell Peralta e outros recursos disponibilizados no classroom.

Limitações conhecidas: Por conta do pequeno número de bits disponível no bitmap e a dificuldade de gerar mudança visual em grande escala nele, o aumento de número de jogadores seria extremamente dificultoso. Portanto, o número de jogadores não ultrapassa 4.
Além disso, sabemos que o sistema de ataque pode ser pouco intuitivo a jogadores iniciantes de nossa implementação, e reconhecemos que isso se deve à captação diferente de resposta de jogador, comparada à vida real, e não há como resolver isso dentro de nossa circunstância dada a restrição à interação de console requisitada pelo Assembly MARS.

