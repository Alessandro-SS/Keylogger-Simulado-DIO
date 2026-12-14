# Keylogger-Simulado-DIO

## 1. Objetivo do projeto

O objetivo desta atividade é estudar o conceito de Keylogger, compreender os riscos relacionados ao monitoramento de teclas e conhecer medidas de prevenção contra esse tipo de ameaça.

O projeto foi analisado em ambiente de estudo, utilizando Python e o Visual Studio Code.

## 2. Estrutura do projeto

**Figura 1 — Organização dos arquivos no VS Code**

Na primeira captura, podemos observar a pasta `KEYLOGGER`, contendo os seguintes arquivos:

- `keylog.txt`: arquivo de texto presente na estrutura do projeto.
- `keylogger_email.py`: arquivo Python relacionado ao projeto.
- `keylogger.pyw`: arquivo principal apresentado na captura.

Essa organização permite separar os arquivos utilizados durante o estudo.

## 3. Bibliotecas utilizadas

**Figura 2 — Importação da biblioteca**

No início do código, aparece a importação:

`from pynput import keyboard`

A biblioteca `pynput` permite trabalhar com eventos de teclado.

Ela também pode ser utilizada em aplicações legítimas, como ferramentas de acessibilidade e automação, mas seu uso para registrar teclas de outras pessoas sem consentimento representa um risco à privacidade e à segurança.

## 4. Análise do código apresentado

**Figura 3 — Definição das teclas ignoradas**

O código apresenta uma estrutura chamada `IGNORAR`, contendo teclas especiais, como Shift, Ctrl, Alt, Caps Lock e Esc.

Essa parte demonstra a preocupação do programa em diferenciar teclas especiais de caracteres comuns.

## 5. Tratamento dos eventos de teclado

**Figura 4 — Função on_press**

A captura mostra a função `on_press`, responsável por tratar os eventos de teclado.

Também aparecem tratamentos para situações como:

- Tecla de espaço.
- Tecla Enter.
- Tecla Tab.
- Tecla Backspace.
- Tecla Esc.

O código demonstra como diferentes eventos de teclado podem ser identificados e tratados.

**Observação de segurança:** a implementação apresentada utiliza um listener de teclado e grava informações em arquivo. Esse comportamento pode funcionar como um keylogger real, pois não se limita necessariamente a uma janela específica. Por isso, não deve ser utilizado para monitorar outras pessoas ou coletar senhas e informações privadas.

## 6. Armazenamento das informações

**Figura 5 — Arquivo keylog.txt**

Na estrutura do projeto, aparece o arquivo `keylog.txt`.

Pelo código apresentado, existe uma rotina que grava informações nesse arquivo.

Esse comportamento demonstra um dos riscos dos keyloggers: informações digitadas podem acabar armazenadas sem que a pessoa perceba.

## 7. Encerramento do listener

**Figura 6 — Finalização do código**

Na parte inferior da segunda captura, aparece a estrutura de listener e a chamada `listener.join()`.

Isso indica que o programa aguarda a execução do processo de escuta de eventos.

## 8. Riscos de segurança

Um keylogger malicioso pode comprometer a privacidade de uma pessoa e expor informações importantes.

Entre os riscos estão:

- Exposição de senhas.
- Coleta indevida de dados pessoais.
- Comprometimento de contas.
- Monitoramento sem consentimento.
- Vazamento de informações confidenciais.

## 9. Medidas de prevenção

Para reduzir os riscos relacionados a keyloggers, algumas medidas são importantes:

- Manter o sistema operacional atualizado.
- Utilizar ferramentas de proteção confiáveis.
- Evitar executar programas desconhecidos.
- Verificar as permissões concedidas aos aplicativos.
- Não compartilhar senhas em computadores não confiáveis.
- Monitorar programas que possuem acesso a recursos de entrada.

## 10. Aprendizados

Durante a análise deste projeto, foi possível compreender:

- O conceito de Keylogger.
- A utilização da biblioteca `pynput`.
- A identificação de eventos de teclado.
- O tratamento de teclas especiais.
- Os riscos associados ao armazenamento de informações digitadas.
- A importância da privacidade e da segurança da informação.

## 11. Conclusão

O estudo do Keylogger Simulado permitiu compreender como eventos de teclado podem ser monitorados por programas e quais riscos esse comportamento representa para a segurança digital.

A atividade reforçou a importância do uso responsável da programação, do respeito à privacidade e da adoção de medidas preventivas contra softwares maliciosos.

**Projeto 2 — Keylogger Simulado: análise e documentação concluídas.**
