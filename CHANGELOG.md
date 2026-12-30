# Novidades do Amot

## 0.2.3 — 30 de dezembro de 2026

### Mascote
- **O mascote agora é animado** em todo o app: acena na tela de entrar, mostra uma barra enchendo enquanto o navegador confirma, voa de foguete na atualização obrigatória. Com "menos movimento" ligado no sistema, ele fica parado.
- **Parabéns ao virar Pro:** depois de ativar a chave, uma janela agradece a assinatura e mostra até quando o Pro vale, com o mascote de coroa. O anúncio do Pro também usa o mascote de coroa.
- **O mascote mostra o que está acontecendo:** fica triste quando o login falha e aparece no aviso de atualização da barra lateral (foguete quando há versão nova, carregando enquanto baixa, nervoso quando um World no ar impede a atualização).

### Correções
- **Acentos trocados por símbolos:** a saída de comandos do Windows (cmd e PowerShell) e arquivos salvos em ANSI ou UTF-16 mostravam "�" no lugar de letras como "ç" e "ã". Agora aparecem certos no terminal, no World de outra pessoa e na CLI. Pastas de Worlds novos mantêm os acentos do nome ("Ação" não vira mais "A__o").
- **Anúncio do Pro com a tela só escura:** depois de fechar o anúncio clicando fora dele, o próximo clique num botão bloqueado escurecia a tela e o cartão do anúncio ficava escondido atrás do escuro. Agora o fundo e o cartão são uma janela só.

### Enterprises e Worlds
- **Trocar de Enterprise:** o menu da conta ganhou "Trocar de Enterprise", e o nome da Enterprise embaixo do título da tela inicial também abre a lista. Nela você escolhe outra Enterprise ou cria uma nova; o World aberto e as abas da Enterprise anterior são fechados.
- **Campos de criação vazios, com exemplo apagado:** o nome da Enterprise, o nome e a descrição do World não vêm mais com "My Enterprise", "My World" e "A local World for Humans and SIs" escritos (era preciso apagar antes de digitar); mostram um exemplo em cinza que some ao digitar. "New World" abre o formulário limpo, sem o nome do World anterior.
- **Pasta do projeto do World:** ao criar um World dá para escolher a pasta ou o repositório do projeto (opcional). Os terminais novos desse World já abrem com ela escolhida (o botão de pasta continua trocando), e os terminais antigos sem pasta passam a abrir nela em vez da pasta interna do World. A pasta fica só neste computador.

## 0.2.2 — 29 de dezembro de 2026

### Atualizações
- **Versão nova agora é obrigatória:** quando sai uma versão mais nova do Amot, uma janela no centro da tela pede para atualizar, com **Atualizar e reiniciar** e **Ver o que mudou**. Ela não fecha (não tem X, e Esc ou um clique fora não a tiram) e fica na tela enquanto o Amot baixa e instala a versão nova; depois o Amot abre de novo sozinho. Sem internet, nada trava.
- **O Amot procura versões novas assim que abre**, em qualquer tela (a de entrar inclusive), e de novo de 30 em 30 minutos. Antes a primeira procura só acontecia na tela inicial.

### Conta no site
- **Plataforma da conta em www.amot.tech/conta:** visão geral, plano, aparelhos, segurança (trocar a senha e encerrar sessões em outros navegadores), perfil e avisos, com um sininho para avisos de segurança (um computador novo entrou na sua conta, a senha mudou) e novidades do Amot.

## 0.2.1 — 29 de dezembro de 2026

### Atenção antes de atualizar
- **Agora é preciso entrar com a conta do Amot** (criada em www.amot.tech) para usar o app. Sem internet, o app abre em modo local.
- **Esta versão e a 0.2.0 não entram nos Worlds uma da outra:** atualize todos os computadores que trabalham juntos.

### Conta do Amot e Pro
- **Entrar pelo site do Amot:** o app abre o navegador em www.amot.tech, que pergunta se "o app Amot gostaria de se conectar à sua conta Amot" e diz para que a conta será usada. Depois de **Autorizar**, clique em **Abrir o Amot** e o app entra sozinho, ou copie o código de 8 letras e digite no app. Criar conta e trocar a senha ficam no site; o app não guarda mais senha.
- **Telas novas de entrar, de escolher a Enterprise e de ativar a chave:** tudo centralizado, com botões largos; a lista de Enterprises mostra quantos Worlds cada uma tem e rola quando é longa; a chave do Pro se escreve sozinha no formato `AMOT-XXXX-XXXX-XXXX`. Só aparece uma janela por vez.
- **O que exige o Pro tem uma estrelinha dourada:** fica cinza e, ao clicar, mostra o que o Pro oferece, com **Ver planos** (www.amot.tech/pricing) e **Já tenho uma chave**. Quem não é assinante vê esse anúncio uma vez ao abrir o app.
- **Sem internet, modo local:** seus Worlds, contextos, Web e app locais continuam; o aviso "Modo local — sem conexão com o Amot" aparece no topo e o multiplayer espera a conexão voltar.
- **Multiplayer é Pro:** hospedar um World na rede, convidar, entrar no World de outra pessoa e os comandos `amot invite create` e `amot world join` pedem o Pro neste computador. No menu da conta: a situação do Pro, **Ativar chave** (`AMOT-XXXX-XXXX-XXXX`) e **Gerenciar conta** (aparelhos conectados, até 3).
- **O anfitrião confere quem entra:** cada convidado mostra a licença do próprio aparelho; sem ela, ou vencida, a entrada é recusada e o convite continua valendo. A licença se renova sozinha antes de vencer.

### Skills dos agentes
- **As skills se atualizam sozinhas, sem esperar uma versão nova do Amot:** quando há skills mais novas no repositório público `tryamot/amot-skills` (ou o Amot trouxe skills mais novas que as do seu Claude Code, Codex ou OpenCode), a barra lateral mostra **Skills desatualizadas** com o botão **Baixar e atualizar skills**. Só são atualizados os agentes que já tinham skills do Amot.
- **Só entra o que o Amot assinou:** o app confere a assinatura de `skills.json` e cada arquivo (nome da pasta, só `.md`, tamanho) antes de usar. Skills que pedem um Amot mais novo que o seu são ignoradas.
- A aba Skills das preferências mostra a versão das skills em uso.

### Conta e instalação
- **O nome com acento aparece certo:** depois do login, "Otávio" não vira mais "OtÃ¡vio" (os caracteres especiais do formulário eram lidos byte a byte).
- **O desinstalador apaga o que o app guardava em `%LOCALAPPDATA%\Amot`:** prints dos cards Web e Device, atualizações baixadas e a escolha de aparelho de cada card Device (além do decodificador). Seus Worlds e a conta ficam.

### Arquivos
- **Textos do Windows abrem certos:** arquivos salvos como "ANSI" (Bloco de Notas, CSV do Excel, `.txt` antigos) apareciam cortados no primeiro acento, como "binário" ou com `�`; agora o Amot lê o acento, o euro e as aspas. Arquivos em UTF-16 (os que o PowerShell 5 grava com `>`) também abrem como texto.

### Terminais
- **Os acentos do `amot` aparecem certos no terminal do Windows:** o console do Windows lia a saída do `amot` com a página de códigos dele (850 ou 1252) e mostrava `Ã§`, `Ã£`... no lugar de `ç`, `ã`. O `amot` agora pede UTF-8 enquanto roda e devolve a página de códigos antiga ao terminar.

### Card Device
- **`amot device … install` espera o tempo que o aparelho precisar** (até 10 minutos), em vez de desistir em 17 segundos: um jogo tem centenas de megabytes.

## 0.2.0 — 28 de dezembro de 2026

### Card Device: celulares e jogos mobile
- **Novo card Device:** abre um emulador do Android Studio dentro do canvas, sem janela separada, ou mostra um celular ligado por USB, ao vivo. Você toca com o mouse, rola com a roda, digita no teclado, e `Esc` volta e o clique do meio vai para o início. Ao clicar no botão do card, uma janela pede o nome e o aparelho (uma lista compacta, com rolagem, para quem tem vários emuladores); os dois podem ser trocados depois, e o nome muda com duplo clique.
- **O card é só a tela:** sem botões, encolhe para abraçar a imagem do aparelho e tem lixeira, correntes e cadeado como os outros cards. **Abrir o card liga o emulador e apagar o card desliga.** `Delete` com o card selecionado apaga, como nos outros.
- **Fluido com placa de vídeo:** emuladores entregam a tela direto ao Amot, em quadros crus desenhados pela placa de vídeo, sem codificar vídeo e **sem baixar nada**. Nos testes foi cerca de 60% mais fluido que o vídeo H.264. Sem placa de vídeo, o emulador abre desenhando pela CPU.
- **Celulares USB e computadores sem placa de vídeo** usam o vídeo H.264 (scrcpy). O Amot não traz decodificador: na primeira vez o card pede a sua permissão e baixa a biblioteca OpenH264 direto da Cisco (cerca de 450 KB), conferindo o arquivo antes de usar. Os avisos de licença (scrcpy, OpenH264) aparecem em "Licenças" no card.
- **O instalador tem uma tela "Celular":** explica com um desenho para que serve o decodificador e deixa você marcar ou não o download; o desinstalador apaga o arquivo.
- **Os terminais operam o aparelho:** `amot team device` cria o card ao lado de um Techlead e `amot device DEV-1 …` tira print, lista a tela, toca, desliza, rola, digita, aperta teclas, abre e para apps, instala APK, lê o logcat e roda comandos no shell do aparelho. `amot device DEV-1 avds` lista os emuladores do computador e `use NOME` escolhe um (abrindo-o). A skill `amot-device` explica o uso, inclusive para jogos (print + coordenadas).
- Precisa do Android SDK (`adb` e `emulator`).

### Telas
- **O card "Choose an Enterprise" não cresce mais sozinho:** ele ganhava cerca de meio pixel por quadro; agora tem largura fixa.

### Card Web
- **Os terminais agora operam a página:** `amot web WEB-1 click`, `hover`, `type`, `press`, `select`, `eval`, `back` e `forward`, além do que já vistoriava (print, texto, console). O alvo é um seletor CSS ou `text=Entrar`. A skill `amot-web` explica o uso.
- Atenção: funciona em qualquer página aberta no card, inclusive sites em que você está logado. O agente só deve operar o que você pediu.

### Atenção
- Os instaladores do Windows ainda **não têm assinatura de código**, então o Windows pode mostrar "Editor desconhecido" ao baixar e instalar pelo navegador. A atualização pelo botão do app não mostra esse aviso.
- Quem está na 0.1.3 ou mais nova chega aqui com **Atualizar e reiniciar**.

## 0.1.10 — 23 de dezembro de 2026

### Terminais
- **A roda do mouse não trava mais nos Techleads:** os avisos que o Amot digita sozinho (tarefa respondida, subterminal parado, Enter) jogavam a tela de volta para o fim a cada vez. Agora quem está lendo o histórico continua onde estava.

### Atenção
- Os instaladores do Windows ainda **não têm assinatura de código**, então o Windows pode mostrar "Editor desconhecido" ao baixar e instalar pelo navegador. A atualização pelo botão do app não mostra esse aviso.
- Quem está na 0.1.3 ou mais nova chega aqui com **Atualizar e reiniciar**.

## 0.1.9 — 22 de dezembro de 2026

### Arquivos no canvas
- **Card `DOC` com PDF:** o PDF agora aparece dentro do card, no leitor do Chromium, em vez de só o cartão com "Abrir no programa padrão".

### Diagnóstico
- `amot team doctor` agora mostra por que o World recusou uma escrita (por exemplo "database is locked"), e a mensagem de erro de uma chamada recusada traz esse motivo.

### Atenção
- Os instaladores do Windows ainda **não têm assinatura de código**, então o Windows pode mostrar "Editor desconhecido" ao baixar e instalar pelo navegador. A atualização pelo botão do app não mostra esse aviso.
- Quem está na 0.1.3 ou mais nova chega aqui com **Atualizar e reiniciar**.

## 0.1.8 — 22 de dezembro de 2026

### Arquivos no canvas
- **Card de arquivo (`DOC`):** arraste um arquivo do Explorer para o canvas, ou cole uma imagem com Ctrl+V (com nada em foco), e nasce um card por arquivo. O Amot guarda uma cópia só de leitura na pasta do World (até 50 MB); o arquivo original nunca é tocado.
- O card mostra imagens (com zoom) e textos. PDFs e outros tipos aparecem como um cartão com **Abrir no programa padrão** (desligado para executáveis).
- Os terminais leem o arquivo com `amot file DOC-1 info|path|text`, com a nova skill `amot-file`.
- Ainda não funciona: Ctrl+V de arquivos copiados no Explorer, e trazer arquivos para um World de outra pessoa.

### Canvas
- O cartão flutuante "<nome> workspace" não aparece mais no canvas.
- A barra de cima agora lista **Note** antes de **Terminal**.
- As **bolinhas** e as **linhas** do fundo do canvas ficaram mais fortes: antes quase não dava para vê-las.

### Techleads
- A corrente amarela acende em qualquer uso real de um card ligado (ver o contexto, pedir tarefa, `peek`, editar nota, usar o card Web, responder), não só nas mensagens entre Techleads.
- Os avisos de resposta e de terminal parado chegam ao Techlead juntos, um por linha, e já com Enter, em vez de ficarem digitados sem enviar.

### Conta
- As senhas das contas locais passam a usar Argon2id, com sal por conta. Contas antigas migram no próximo login.

### Correções
- **Atualizar e reiniciar** baixa a última release, não a que tinha sido oferecida antes.

### Atenção
- Os instaladores do Windows ainda **não têm assinatura de código**, então o Windows pode mostrar "Editor desconhecido" ao baixar e instalar pelo navegador. A atualização pelo botão do app não mostra esse aviso.
- Quem está na 0.1.3 ou mais nova chega aqui com **Atualizar e reiniciar**.

## 0.1.7 — 22 de dezembro de 2026

### Techleads
- **Aviso de subterminal parado:** quando um subterminal fica 2 minutos sem escrever com uma tarefa sua aberta, o Techlead que a mandou recebe uma linha no próprio terminal: "TERM-3 está parado há 2 min com MSG-50 aberta", com os comandos para ver a tela (`amot team peek TERM-3`) e para desistir da tarefa (`amot team cancel MSG-50`). O aviso vem uma vez por silêncio e não aparece enquanto o Techlead espera a tarefa com `amot team wait`. Só vale para terminais deste computador.

### Atenção
- Os instaladores do Windows ainda **não têm assinatura de código**, então o Windows pode mostrar "Editor desconhecido" ao baixar e instalar pelo navegador. A atualização pelo botão do app não mostra esse aviso.
- Quem está na 0.1.3 ou mais nova chega aqui com **Atualizar e reiniciar**.

## 0.1.6 — 22 de dezembro de 2026

### Card Web: mais controle para os terminais
- `amot web WEB-1 screenshot` ganhou opções: `--scroll`, `--delay`, `--wait-for`, `--full-page`, `--width` e `--zoom`. A imagem sai no tamanho do card, qualquer que seja o zoom do canvas.
- `amot web WEB-1 scroll` rola a página até uma posição em pixels ou até um elemento.
- Um card Web que um terminal consulta passa a ser desenhado fora da tela, escondido mas vivo, e o `amot` tenta de novo enquanto a página sobe.
- `amot team web [endereço]`: um Techlead cria um card Web ao lado dele, já acorrentado a ele.

### Techleads e diagnóstico
- `amot team doctor` mostra o estado da comunicação entre os terminais e o app: versão, tempo ligado, fila de pedidos e prazos. Um pedido que expira agora diz quanto esperou e se a janela parou de responder.
- As mensagens de erro ficaram mais claras: pedir tarefa a outro Techlead ou acorrentar um terminal de fora do time aponta para `amot team say`. Quando o `amot` de um terminal é de outra versão que o app, o erro avisa.
- `amot team whoami` lista os comandos do papel do terminal.

### Correções
- **Janela minimizada ou escondida:** o app agora continua respondendo aos terminais e entregando as mensagens digitadas, em vez de deixar tudo expirar até a janela voltar.
- Na aba de skills, a lista de nomes (`amot`, `amot-context`, `amot-notes`, `amot-team`, `amot-techlead`, `amot-web`) não passa mais por cima do botão **Instalar em todos**. A lista agora fica numa linha própria, abaixo do botão, e quebra quando é longa.
- Na aba de skills, a lista de nomes (`amot`, `amot-context`, `amot-notes`, `amot-team`, `amot-techlead`, `amot-web`) não passa mais por cima do botão **Instalar em todos**. A lista agora fica numa linha própria, abaixo do botão, e quebra quando é longa.

### Atenção
- Os instaladores do Windows ainda **não têm assinatura de código**, então o Windows pode mostrar "Editor desconhecido" ao baixar e instalar pelo navegador. A atualização pelo botão do app não mostra esse aviso.
- Quem está na 0.1.3 ou mais nova chega aqui com **Atualizar e reiniciar**.

## 0.1.5 — 21 de dezembro de 2026

### Card Web: os olhos dos terminais
- Os terminais do Amot agora conseguem ver o que o card Web mostra, com o comando `amot web`: `status`, `open <endereço>`, `reload`, `screenshot` (salva uma imagem e devolve o caminho), `text` (título e texto visível) e `console` (erros e avisos da página).
- `amot web WEB-1 serve ./dist` publica uma pasta de build no card, só no seu computador (`127.0.0.1`). Serve para o agente conferir o resultado de uma compilação sem subir um servidor.
- O texto e o console da página chegam marcados como **não confiáveis**, porque uma página pode tentar dar ordens ao agente.
- Só leitura e navegação: o terminal não clica, não digita e não roda scripts na página.

### Techleads
- **`amot team say`**: um terminal Techlead fala direto com outro Techlead do mesmo computador, sem fila. A corrente entre eles fica amarela por alguns segundos.
- **`amot team peek TERM-N`**: o Techlead lê o que um subterminal mostra na tela agora, para saber se ele está trabalhando ou parado.
- **`amot team ask --key`**: repetir um pedido com a mesma chave não cria tarefas duplicadas. Se a resposta demora, o `amot` tenta de novo sozinho.
- Uma tarefa que ficou "entregue" quando o Amot foi fechado agora termina como falha, com o motivo, e a fila deixa de ficar presa atrás dela.

### Atualização
- O Amot passa a procurar versão nova também a cada visita à tela inicial e a cada 30 minutos com o app aberto. Erros dessa verificação automática são ignorados em silêncio.

### Atenção
- Os instaladores do Windows ainda **não têm assinatura de código**, então o Windows pode mostrar "Editor desconhecido" ao baixar e instalar pelo navegador. A atualização pelo botão do app não mostra esse aviso.
- Quem está na 0.1.3 ou na 0.1.4 chega aqui com **Atualizar e reiniciar**. Quem ainda está na 0.1.2 ou antes precisa instalar à mão, uma vez.

## 0.1.4 — 21 de dezembro de 2026

Esta versão não muda nada no uso do Amot. Ela existe para a **atualização automática**: quem está na 0.1.3 vê **Atualizar e reiniciar** na barra lateral da tela inicial e chega aqui com um clique.

### Atenção
- Os instaladores do Windows ainda **não têm assinatura de código**, então o Windows pode mostrar "Editor desconhecido" ao baixar e instalar pelo navegador. A atualização pelo botão do app não mostra esse aviso.

## 0.1.3 — 21 de dezembro de 2026

### Atualização automática
- Quando há uma versão nova, a barra lateral da tela inicial mostra **Atualizar e reiniciar**. Um clique baixa a atualização, mostra o progresso, fecha o Amot, troca os programas e abre o Amot de novo, sem navegador e sem assistente de instalação.
- A atualização só é aceita se vier assinada pelo Amot: o app confere a assinatura e o SHA-256 de cada arquivo antes de instalar, e nunca troca por uma versão mais antiga.
- Quando o navegador do card Web não mudou, o Amot baixa só o pacote leve (cerca de 73 MB, em vez de 210 MB).
- Se algo falhar, o Amot antigo continua funcionando e a tela diz o que houve. O registro da atualização fica em `%LOCALAPPDATA%\Amot\updates\update.log`.
- Se um World estiver mantido no ar com o Amot fechado, o Amot espera: pare o World pelo painel dele e clique em "Tentar de novo".

### Atenção
- **Quem está na 0.1.2 ou antes precisa instalar a 0.1.3 à mão, uma vez.** As próximas versões chegam pelo botão.
- A atualização automática é só para o **Windows** por enquanto. No Linux, o botão abre a página de download.

## 0.1.2 — 18 de dezembro de 2026

### Verificar atualizações
- No pé da barra lateral da tela inicial, o Amot agora procura uma versão nova ao abrir. Quando há uma, aparece o aviso "Amot X disponível" com o botão **Baixar atualização**, que abre a página de download.
- Sem versão nova, a linha **Verificar atualizações** mostra se você está em dia e deixa verificar de novo na hora.
- Por enquanto o Amot só avisa: você baixa e instala a versão nova.
- Para desligar a verificação ao abrir, defina a variável de ambiente `AMOT_NO_UPDATE_CHECK`.

## 0.1.1 — 18 de dezembro de 2026

### Atenção antes de atualizar
- **O World passa a guardar só o estado atual.** Na primeira vez que você abrir um World com a 0.1.1, o Amot apaga o histórico de alterações dele. Notas, terminais, zonas, correntes, posições e tarefas continuam como estavam.
- **Essa conversão não tem volta.** Um World aberto na 0.1.1 não abre mais na 0.1.0. Se quiser poder voltar, copie antes o arquivo `.amot\world.db` da pasta do World, com o Amot fechado.
- **Todos precisam atualizar.** Quem tentar entrar num World da 0.1.1 com a versão antiga vê a mensagem "Este World está numa versão mais nova do Amot. Atualize o app para entrar."

### World sempre no ar
- O World pode continuar no ar com o Amot fechado: ligue "Manter este World no ar com o Amot fechado". Ao abrir o Amot de novo, ele se reconecta ao World que já está rodando.
- A conexão com o World agora é criptografada (TLS), com o certificado do próprio World.
- Cada World tem um dono. O dono, ou um administrador, convida pessoas, vê quem participa e remove participantes.
- Convidados voltam ao World pela lista de recentes, sem precisar de um novo convite.
- Ao criar um World, o Amot pergunta onde ele fica. "Nos servidores do Amot" aparece como "Em breve".

### Lista de Worlds
- Cada World da lista tem um menu ⋮ com Entrar, Alterar apelido, Favoritar e Excluir.
- O apelido fica só no seu computador.
- Excluir pede confirmação e só tira o World da lista: nada dentro dele é apagado.

### Equipe de agentes
- O Techlead edita as notas que estão no contexto dele com `amot note edit`.
- O Techlead também organiza o canvas com `amot canvas`: move, redimensiona, renomeia, remove, muda a cor e liga ou desliga correntes entre os componentes do contexto dele. Ao mover uma zona, o que está dentro vai junto.
- O Techlead só mexe no que está no contexto dele, nunca no terminal de outra pessoa.
- As alterações da equipe chegam ao World na hora. Antes, com muitos agentes trabalhando juntos, algumas ficavam esperando na fila.
- Responder a uma tarefa que já foi encerrada agora diz como ela terminou (respondida, cancelada ou com falha), em vez de só dizer que ela não está aberta.

### Notas
- A nota é salva logo que você para de digitar. O terminal já lê o texto novo na consulta seguinte, sem precisar clicar fora da nota.

### Privacidade
- O World não guarda mais quem fez o quê nem quando. Saíram o painel "Atividade recente", a "última atividade" de cada pessoa e o registro de quem digitou num terminal. Cada membro cuida dos próprios atos.

### Desempenho
- O canvas só é redesenhado quando algo muda, e os terminais só refazem as linhas quando a tela muda. O Amot fica mais leve parado.
- Salvar uma alteração não fica mais lento com o tempo de uso do World, e o arquivo do World não cresce mais a cada alteração.

### Correções
- Redimensionar um card pelos cantos de cima ou da esquerda volta a mover essas bordas.
- No painel Acessos, os botões Revogar e Administrar ficam sempre na borda direita.
- O login pelo navegador não cai mais quando o navegador abre uma conexão e não a usa.
- A aba "Criar conta" do login volta a mostrar os campos.

## 0.1.0 — 16 de dezembro de 2026

Primeira versão pública, para Windows e Linux.

- Card Web: mostra um site ao vivo dentro do canvas. O site não muda com o zoom do canvas: só redimensionar o card muda o layout. A rolagem tem a mesma velocidade do Chrome.
- Zoom do canvas pela roda do mouse, em passos de 10%.
- Copiar e colar funcionam no convite, no terminal e nos campos.
- Tela de login no navegador, em português, com aviso de que a janela pode ser fechada depois de entrar.
- Pacote para Linux (x86_64), instalado só para o seu usuário, sem root.
- Instalador para Windows, só para o seu usuário, sem administrador, com o Chromium do card Web e as skills dos agentes.
