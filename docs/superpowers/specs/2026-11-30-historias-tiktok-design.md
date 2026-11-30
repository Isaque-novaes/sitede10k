# Máquina de histórias para o TikTok: design

Data: 2026-11-30
Status: aprovado nas conversas, aguardando a leitura final do documento

## 1. Intenção e porquê

O usuário quer **ganhar dinheiro no TikTok** com vídeos de histórias, postados **todos os dias**, sem precisar escrever, gravar ou editar cada um. O caminho escolhido é o **Programa de Recompensas para Criadores** do TikTok, que paga por visualização em vídeos originais com mais de 1 minuto.

A conta usada é a **Estúdio Dez** do TikTok, que é uma conta pessoal (não comercial) e por isso pode entrar no programa. O usuário decidiu que ela **deixa de falar de sites** e passa a ser só de histórias, **mantendo o nome Estúdio Dez**. O Jarvis e a marca de sites continuam existindo no repositório `sitede10k`, mas não fazem parte deste projeto.

Requisitos do programa no Brasil (pesquisados em 2026-11-30): ter 18 anos ou mais, conta pessoal, 10 mil seguidores, 100 mil visualizações nos últimos 30 dias, vídeos com **mais de 1 minuto** e **conteúdo original**. O TikTok exclui do programa conteúdo com "pouca contribuição ou edição original", vídeos de slides e imagens de baixa qualidade. Cinco violações das regras em 30 dias tiram a conta do programa.

## 2. Objetivos, não-objetivos e anti-objetivos

**Objetivos**
- Todo **sábado de manhã**, entregar no app do Claude um **lote de 7 vídeos** prontos para postar, um para cada dia de domingo a sábado.
- Cada lote tem **5 histórias completas e 1 história em 2 partes**. A parte 2 é postada no dia seguinte à parte 1.
- Cada vídeo:
  - tem entre **65 e 90 segundos**, nunca menos de 61;
  - é vertical (1080 x 1920);
  - conta um **drama do dia a dia com reviravolta** (família, trabalho, vizinhos, relacionamento), **em 1ª pessoa, como se fosse real**;
  - é narrado por uma **voz de IA natural em português do Brasil**, de mulher ou de homem conforme o protagonista;
  - mostra **cenas de vídeo do Pexels** que combinam com cada parte da história;
  - tem **legenda grande que aparece palavra por palavra**, sincronizada com a voz;
  - tem **trilha instrumental leve, de licença livre**, embaixo da narração.
- Junto com os vídeos vai um texto com, para cada vídeo: o dia e o horário sugerido, a legenda do post, as hashtags e o lembrete de ligar o selo de conteúdo de IA.
- As histórias nunca se repetem: o sistema guarda o que já foi usado.
- Custo em dinheiro zero.

**Não-objetivos (ficam fora)**
- Postar sozinho no TikTok. O TikTok só deixa um app próprio postar como privado e não aprova app feito para a própria conta. O usuário agenda o lote no TikTok Studio, no navegador do computador, que aceita agendar com até 10 dias de antecedência.
- Imagens geradas por IA (deixaram de ser grátis no Gemini).
- Responder comentários, medir resultados, trocar o nome ou a bio da conta, postar em outras redes.
- Qualquer conteúdo sobre sites ou sobre o Estúdio Dez como agência.

**Anti-objetivos (se acontecer, falhou mesmo funcionando)**
- **Pessoa, empresa ou lugar real numa história.** Todos os nomes são inventados, e nenhuma história pode parecer uma acusação contra alguém que existe.
- **Uma pessoa reconhecível do Pexels aparecer como vilã ou em situação humilhante.** A licença do Pexels proíbe mostrar pessoas identificáveis de forma negativa ou ofensiva. Numa história de traição, o "marido traidor" nunca é o rosto de alguém do banco de vídeos.
- **Conteúdo que tira o vídeo das recomendações ou gera violação:** violência explícita, sexo, autolesão, menores em situação de risco, drogas, ódio.
- **Cara de vídeo feito em série.** Mesmo gancho, mesma estrutura e mesmas cenas toda semana levam à marcação "não original" e derrubam o ganho.
- **Cobrança surpresa** no Google ou em qualquer serviço.
- **Postar por automação de navegador ou por API não oficial do TikTok** (risco de banir a conta).
- Chave de API exposta no chat, em arquivo do repositório ou em variável de ambiente.

## 3. Restrições

- **Custo:** só planos gratuitos. A sessão semanal gasta uma parte do plano do Claude do usuário, e ele aceitou isso.
- **Voz (Gemini, plano grátis):** a cota grátis de voz é pequena e o Google não publica o número. Fontes de 2026 falam em cerca de 10 a 20 pedidos por dia, por modelo e por projeto. Por isso: **um único pedido de voz por vídeo**, no máximo 7 por lote mais algumas tentativas de novo. A voz do Gemini não devolve o tempo de cada palavra.
- **Chave do Gemini:** precisa ser de um projeto **sem faturamento ativado**. Num projeto com cartão cadastrado, as chamadas passam a ser cobradas. O Jarvis usa o Google Cloud com cartão (Google Maps), então a chave usada aqui deve vir de outro projeto, criado no Google AI Studio.
- **Pexels:** grátis, sem crédito obrigatório. A busca pede a chave no cabeçalho `Authorization` sem o prefixo "Bearer" (é assim que o Jarvis já faz). Os arquivos de vídeo vêm de `videos.pexels.com`.
- **Rede do ambiente na nuvem:** hoje bloqueia `api.pexels.com` e `videos.pexels.com`. Precisa liberar esses e o site de onde vier a trilha. O Gemini (`generativelanguage.googleapis.com`) já passa.
- **Chaves:** entram pelo formulário seguro de credenciais do ambiente (o proxy injeta no cabeçalho), nunca pelo chat.
- **ffmpeg** do ambiente já tem tudo o que é preciso: libass para a legenda, libx264, aac, sidechaincompress para baixar a música sob a voz e loudnorm.
- **Entrega pelo app do Claude:** os arquivos somem quando o contêiner da sessão é recolhido. O usuário sabe e baixa no próprio sábado.
- **Idioma e estilo:** tudo em português do Brasil, linguagem simples, sem travessão nos textos (estilo do usuário).

## 4. Abordagens consideradas

| | Abordagem | Vantagens | Custos |
|---|---|---|---|
| **1 (escolhida)** | Sessão semanal do Claude escreve as histórias; script em Node monta tudo; ffmpeg renderiza com legenda ASS | Confiável, rápido (minutos para 7 vídeos), mesma base do Jarvis (Node 22, `node --test`) | Efeitos de legenda limitados ao que o ASS faz (aparecer, crescer, mudar de cor) |
| 2 | Igual à 1, mas a legenda é uma página animada gravada pelo navegador | Liberdade visual total | Gravação em tempo real (lenta) e sujeita a engasgos e quadros perdidos |
| 3 | GitHub Actions roda tudo sozinho, com o Gemini escrevendo | Não gasta o plano do Claude | Histórias mais fracas, e a entrega deixaria de ser pelo app do Claude, que foi a escolha do usuário |

**O usuário escolheu a 1.** Se um dia quiser legendas mais elaboradas, só a parte de renderização muda.

Também descartados:
- **Voz pelo serviço de leitura do navegador Edge.** É grátis e daria o tempo de cada palavra, mas é um uso não oficial que pode quebrar ou violar os termos.
- **Imagens de IA.** Não são mais grátis.
- **Vídeo de jogo ao fundo.** Tem direitos autorais e cai como "não original".

## 5. O que o usuário decidiu

| Decisão | Escolha |
|---|---|
| Objetivo | Programa de Recompensas (vídeos de 65 a 90 s) |
| Conta | Estúdio Dez no TikTok, que vira só de histórias e mantém o nome |
| Orçamento | Grátis no começo |
| Tema | Dramas do dia a dia com reviravolta |
| Voz | Voz de IA natural |
| Apresentação | Como se fosse real, em 1ª pessoa, contada pelo protagonista |
| Visual | Cenas do Pexels com legenda grande palavra por palavra |
| Formato | Misturado: 5 completas e 1 em 2 partes por lote |
| Música | Trilha leve de licença livre |
| Entrega | Lote semanal de 7, no app do Claude, sábado de manhã |
| Código | Repositório novo e privado |

Limites que o Claude propôs e o usuário aceitou: nomes, empresas e lugares sempre inventados; selo de conteúdo de IA ligado ao agendar (o TikTok exige para voz de IA realista, e o selo não diz que a história é inventada); uma voz fixa de mulher e uma de homem; o Claude escreve as histórias; repositório `estudio-dez-historias`.

Decisões do Claude na leitura final (o usuário pode corrigir):
- **Sem aprovação antes de renderizar.** O usuário assiste aos vídeos quando agenda e pode pular algum.
- **A história em 2 partes fica no meio da semana** (quarta e quinta). Assim as duas partes ficam sempre no mesmo lote.
- **Horário sugerido padrão de 19h** (Brasília), configurável.

## 6. Como funciona

### 6.1 Peças

1. **Repositório privado `estudio-dez-historias`** no GitHub do usuário, em Node 22 (ES modules), testes com `node --test`. Este documento é copiado para lá.
2. **Ambiente na nuvem próprio** para o repositório, com:
   - a rede liberada para o Pexels e para o site da trilha;
   - as chaves do Gemini e do Pexels salvas como credenciais;
   - um script de preparo que roda `npm ci`.
3. **Tarefa agendada semanal** (sábado de manhã, horário de Brasília), que abre uma sessão nova do Claude nesse ambiente, com aviso no celular. A sessão:
   - escreve as histórias;
   - roda o script;
   - confere os vídeos;
   - manda os 7 arquivos e o texto do lote para o usuário pelo app;
   - grava o histórico.
4. **Guia de roteiro** (`guia/roteiro.md`) que a sessão lê antes de escrever. Contém as regras de gancho, estrutura, tamanho, temas proibidos, nomes inventados, variação e formato do arquivo.
5. **Script do lote** (`npm run lote -- <pasta-do-lote>`), que pega as 7 histórias escritas e devolve 7 MP4 e o texto do lote.
6. **Biblioteca de trilhas** (cerca de 8 a 12 faixas instrumentais calmas e tensas) guardada no repositório, com a licença e o crédito de cada uma num arquivo ao lado.

### 6.2 Fluxo de um lote

1. **Escrever.** A sessão lê o guia e o histórico (títulos, resumos, ganchos e cenas já usados) e escreve 6 histórias: 5 completas e 1 em 2 partes. Isso dá 7 arquivos JSON na pasta do lote.

   Cada arquivo traz:
   - dia de postagem e número da parte, se houver;
   - gênero do protagonista (decide a voz);
   - título interno e resumo de uma linha;
   - texto do **gancho na tela** (aparece nos 3 primeiros segundos);
   - o **texto narrado**, dividido em trechos;
   - para cada trecho, uma **descrição de cena em inglês** para a busca no Pexels;
   - o tom de leitura;
   - legenda do post e hashtags;
   - clima da trilha (calma, tensa ou triste).

   A parte 1 termina em suspense, com "parte 2 amanhã". A parte 2 abre com uma recapitulação de poucos segundos e também passa de 1 minuto sozinha.
2. **Validar.** O script confere:
   - todos os campos estão presentes;
   - o tamanho do texto está dentro da faixa que dá 65 a 90 s (contagem de palavras calibrada pela velocidade real da voz);
   - não há palavras proibidas nem repetição de título ou gancho do histórico.

   Se reprovar, a sessão reescreve antes de gastar a cota de voz.
3. **Voz.** Um pedido ao Gemini por vídeo, com o texto inteiro e uma instrução de tom (desabafo, contido, indignado). O áudio é salvo em WAV. Se o modelo principal estiver sem cota, o script tenta o próximo modelo de voz grátis da lista, que fica na configuração. Se a duração final ficar abaixo de 61 s ou acima de 90 s, o vídeo é refeito uma vez com o texto ajustado.
4. **Tempo das palavras.** Como o Gemini não devolve o tempo de cada palavra, o script obtém esse tempo localmente a partir do áudio e alinha com o texto conhecido. A legenda não pode ficar mais de 0,15 s fora da fala.
5. **Cenas.** Para cada trecho, o script busca no Pexels (vídeos verticais, qualidade média ou HD) e escolhe um clipe que ainda não foi usado. Ele dá preferência a cenas sem rosto reconhecível: mãos, objetos, ambientes, costas, silhuetas, janelas, ruas. O clipe é cortado no tempo do trecho, com um zoom lento para dar movimento.
6. **Montar.** O ffmpeg junta:
   - as cenas, escurecidas de leve para a legenda aparecer;
   - o gancho na parte de cima nos primeiros segundos;
   - a etiqueta "Parte 1/2" ou "Parte 2/2" quando houver;
   - a legenda palavra por palavra no centro, fora das áreas cobertas pelos botões do TikTok, em fonte bem grossa com contorno, com a palavra falada destacada;
   - a voz;
   - a trilha no clima pedido, baixando sozinha quando a voz fala;
   - o volume final normalizado (cerca de -14 LUFS).

   Saída: H.264 + AAC, 30 qps, 1080 x 1920, de preferência até 50 MB por arquivo.
7. **Conferir.** O script confere a duração, o tamanho do arquivo e se o vídeo abre. A sessão extrai alguns quadros de cada vídeo e olha se a legenda está legível e se a cena faz sentido.
8. **Entregar.** A sessão manda os 7 MP4 e o arquivo `lote.md` pelo app do Claude, com aviso no celular. O `lote.md` traz, para cada vídeo:
   - dia e horário sugerido (padrão 19h de Brasília, configurável);
   - legenda do post e hashtags;
   - o lembrete do selo de IA;
   - o crédito da trilha, se a licença pedir.

   A mensagem final da sessão diz, em poucas linhas, como agendar no TikTok Studio.
9. **Guardar o histórico.** O resumo das histórias, os ganchos e os números dos clipes do Pexels usados entram num arquivo de histórico versionado. A sessão faz commit e push dele direto na branch principal do repositório `estudio-dez-historias`. **O usuário autoriza aqui esse push semanal na branch principal**, só para os arquivos de histórico e lote.

### 6.3 Variação (contra "não original")

O guia de roteiro obriga variação dentro do lote e entre lotes:
- tipos de gancho diferentes (pergunta, frase chocante, "nunca contei isso pra ninguém", começo pelo fim);
- cenários diferentes (família, trabalho, vizinhos, relacionamento, amizade, herança, casamento);
- tipos de reviravolta diferentes;
- vozes que se alternam conforme o protagonista.

O script recusa clipes do Pexels já usados nas últimas 4 semanas.

### 6.4 Quando algo falha

- **Cota de voz acabou no meio:** a sessão entrega os vídeos que ficaram prontos e agenda para si mesma um lembrete no dia seguinte para gerar o resto. Avisa o usuário quantos faltam.
- **Pexels sem resultado bom:** o script tenta descrições mais genéricas (ambiente, objeto). Se ainda faltar, usa um clipe neutro de ambiente.
- **Qualquer outra falha:** a sessão para, diz em linguagem simples o que aconteceu e o que já ficou pronto. Nada é postado em lugar nenhum de qualquer forma.

## 7. Qualidade e testes

- Testes automáticos (`node --test`) para:
  - validação das histórias;
  - estimativa de duração;
  - alinhamento do texto com os tempos das palavras;
  - geração da legenda ASS;
  - escolha de clipes (sem repetir, preferindo sem rosto);
  - montagem do comando do ffmpeg;
  - texto do `lote.md`;
  - leitura e gravação do histórico.
- As integrações (Gemini, Pexels) são testadas com respostas gravadas, sem chamar as APIs de verdade nos testes.
- Um teste de ponta a ponta com uma história de exemplo, voz gravada e clipes de exemplo gera um MP4 de verdade e confere duração, resolução e tamanho.
- Antes de ligar a tarefa semanal, gerar um lote real e mostrar ao usuário para aprovação do visual (fonte, cores da legenda, volume da trilha).

## 8. Deixado para o construtor

- Como obter o tempo das palavras. Opções: um reconhecedor de fala local, como Whisper com tempo por palavra ou Vosk com modelo em português, ou um método por pausas e proporção dentro da frase como reserva. Basta cumprir a tolerância de 0,15 s. Se precisar baixar um modelo, liberar o site dele na rede do ambiente e baixar no script de preparo.
- De qual biblioteca vem a trilha. A licença precisa permitir uso em redes sociais e guardar o arquivo no repositório privado, e o crédito vai no `lote.md` se a licença pedir.
- A fonte da legenda, que deve vir de um pacote npm, por exemplo do Fontsource, para não depender de site bloqueado. As cores e o estilo exato serão aprovados pelo usuário no lote de teste.
- Os nomes das duas vozes do Gemini (uma de mulher, uma de homem) e a lista de modelos de voz de reserva.
- O minuto exato do horário da tarefa de sábado, entre 7h e 9h de Brasília.
- A estrutura de pastas, o esquema exato do JSON e os nomes de arquivos.

## 9. Riscos a confirmar na construção

| Risco | O que fazer |
|---|---|
| A cota grátis de voz do Gemini ser menor que 7 por dia, ou o modelo 2.5 não estar disponível para a chave | Testar com a chave real logo no início. Configurar modelos de reserva. Se não der, voltar ao usuário antes de seguir |
| O proxy de credenciais injetar "Bearer" antes da chave do Pexels, e o Pexels recusar | Testar uma busca. Se falhar, o usuário salva a chave nas configurações do ambiente sem prefixo |
| O app do Claude não aceitar arquivos de ~50 MB | Testar com um vídeo real. Se precisar, reduzir a taxa de bits |
| A sessão aberta pela tarefa agendada não ter o repositório clonado, ou não conseguir fazer push na branch principal | Testar disparando a tarefa uma vez. O texto da tarefa inclui como clonar o repositório se ele não estiver lá |
| O alinhamento das palavras ficar fora da tolerância | Usar o método de reserva e mostrar ao usuário no lote de teste |
