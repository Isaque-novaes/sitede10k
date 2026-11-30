# Máquina de histórias para o TikTok: plano de construção

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Todo sábado, uma sessão do Claude escreve 7 histórias de drama e um script em Node transforma cada uma num vídeo vertical de 65 a 90 s. O vídeo tem voz do Gemini, cenas do Pexels, legenda palavra por palavra e trilha. Os 7 vídeos e o texto do lote são entregues pelo app do Claude.

**Architecture:** Repositório privado novo `estudio-dez-historias`, em Node 22 (ES modules) com `node --test`, no mesmo estilo do Jarvis: nomes em português e serviços externos injetáveis para teste. O script `npm run lote` passa por etapas que gravam arquivos na pasta do lote (voz, palavras, clipes, legenda, vídeo) e pula o que já existe, então pode ser retomado depois de uma falha. O tempo das palavras vem do Vosk (Python) alinhado ao texto conhecido. O ffmpeg monta o vídeo com legenda ASS.

**Tech Stack:**
- Node 22, `node:test`;
- ffmpeg e ffprobe 6.1 (com libass, libx264, aac, sidechaincompress, loudnorm);
- Python 3.13 com `vosk==0.3.45` e o modelo `vosk-model-small-pt-0.3`;
- API REST do Gemini (voz) e API do Pexels (vídeos);
- fonte Montserrat Black do pacote `@expo-google-fonts/montserrat`.

**Spec:** `docs/superpowers/specs/2026-11-30-historias-tiktok-design.md` (está no `sitede10k` e é copiado para o repositório novo na Task 1).

## Global Constraints

- O repositório é `Isaque-novaes/estudio-dez-historias`, privado. Todos os caminhos deste plano são relativos à raiz dele.
- Node `>=22`, `"type": "module"`. A única dependência npm é `@expo-google-fonts/montserrat`. A única dependência Python é `vosk==0.3.45`.
- O código **nunca** lê nem envia chave: o proxy do ambiente injeta `x-goog-api-key` no Gemini e `Authorization` no Pexels. Nada de chave em arquivo, variável de ambiente ou log.
- Textos que o usuário lê (mensagens de erro, `lote.md`, guias) ficam em português do Brasil simples, **sem travessão** (nem `—` nem `–`).
- Vídeo: 1080 x 1920, 30 qps, H.264 `-crf 23 -maxrate 4M -bufsize 8M`, AAC 160k, `+faststart`, no máximo 50 MB. Duração entre 61 e 91 s, com alvo de 65 a 90.
- Volume final normalizado em `loudnorm=I=-14:TP=-1.5:LRA=11`.
- Dias: `domingo, segunda, terca, quarta, quinta, sexta, sabado`. O lote é entregue no sábado e posta de domingo (+1 dia) a sábado (+7 dias). A história em 2 partes ocupa quarta (parte 1) e quinta (parte 2).
- Horário sugerido padrão: `19:00`.
- A sessão semanal faz push na `main` só de `historico/` e de `lotes/*/` (`*.json` e `lote.md`). Os arquivos `*.mp4`, `*.wav` e `cache/` ficam no `.gitignore`.

## Review Focus

1. **O Gemini responde 200 sem áudio** (bloqueio de segurança, `finishReason` diferente de `STOP`, sem `inlineData`). O esperado é um erro claro, nunca um WAV vazio. O teste fica na Task 4.
2. **A busca no Pexels não acha nada utilizável** (zero resultados, só vídeos horizontais ou todos já usados). O esperado é cair na consulta de reserva do cenário e depois na reserva geral, sem travar o lote. O teste fica na Task 6.
3. **O texto da história tem `{`, `}`, `\`, quebra de linha ou uma palavra comprida demais.** O esperado é a legenda sair escapada e quebrada, sem virar comando do ASS. O teste fica na Task 7.
4. **Rodar de novo depois de parar no meio** (cota de voz acabou no 4º vídeo). O esperado é não gastar voz de novo nos vídeos que já têm `voz.wav` e terminar só os que faltam. O teste fica na Task 11.
5. **A voz sai um pouco fora da faixa** (58 s ou 94 s). O esperado é ajustar o ritmo em até 8% sem novo pedido de voz, e só pedir reescrita além disso. O teste fica na Task 4.

---

### Task 1: Repositório, ambiente e chaves

Infraestrutura e sondagens, sem TDD. Se alguma sondagem falhar de um jeito que mude o plano, **pare e fale com o usuário**.

**Files:**
- Create: `README.md`, `docs/design.md` (cópia da spec), `docs/plano.md` (cópia deste plano), `.gitignore`

- [ ] **Step 1: Criar o repositório privado e clonar**

```bash
gh api user/repos -f name=estudio-dez-historias -F private=true -f description="Máquina de histórias do Estúdio Dez para o TikTok"
```
Em seguida:
- `mcp__claude-code-remote__add_repo` (owner `Isaque-novaes`, repo `estudio-dez-historias`, access `push`);
- clonar em `/home/user/estudio-dez-historias`;
- `mcp__claude-code-remote__register_repo_root`.

- [ ] **Step 2: Criar o ambiente na nuvem e mover esta sessão para ele**

Antes, chamar `get_environment` para usar os dados atuais.

`mcp__claude-code-remote__create_environment` com:
- `name: "estudio-dez-historias"`
- `scope: "personal"`
- `repositories: ["Isaque-novaes/estudio-dez-historias"]`
- `allowed_hosts: ["api.pexels.com", "videos.pexels.com", "alphacephei.com", "freepd.com"]`
- `allow_package_managers: true`, `allow_mcp_servers: true`
- `switch_session: "network_only"`
- sem `setup_script` (ele entra na Task 13)

Antes de chamar, dizer ao usuário numa frase o que vai ser criado e por quê.

- [ ] **Step 3: Pedir as duas chaves pelo formulário seguro**

- `request_credential` para `generativelanguage.googleapis.com`, com `header_name: "x-goog-api-key"` e `display_name: "Chave do Gemini (AI Studio, projeto sem faturamento)"`.
- `request_credential` para `api.pexels.com`, com `header_name: "Authorization"` e `display_name: "Chave do Pexels"`.

Antes, explicar que a chave do Gemini deve ser de um projeto **sem cartão** criado no AI Studio, e não do projeto do Jarvis.

- [ ] **Step 4: Sondar o Gemini**

Run: `curl -s "https://generativelanguage.googleapis.com/v1beta/models?pageSize=200" | python3 -c "import sys,json; print([m['name'] for m in json.load(sys.stdin)['models'] if 'tts' in m['name']])"`

Expected: uma lista com pelo menos um modelo `...-tts`. Anotar a lista (ela vira `CONFIG.voz.modelos` na Task 2, na ordem: flash primeiro, pro por último ou fora).

Depois, gastar **um** pedido de voz com o texto "Teste de voz." e a voz `Sulafat` (corpo igual ao da Task 4). Expected: `candidates[0].content.parts[0].inlineData.data` não vazio. Se der 429 ou 404 em todos os modelos, parar e falar com o usuário.

- [ ] **Step 5: Sondar o Pexels**

Run: `curl -s -o /dev/null -w '%{http_code}\n' "https://api.pexels.com/videos/search?query=rain%20window&orientation=portrait&per_page=1"`

Expected: `200`. Com 401, o proxy está mandando "Bearer". Nesse caso, pedir ao usuário que salve a chave do Pexels nas configurações do ambiente **sem prefixo** e testar de novo.

Depois, baixar o `link` do primeiro `video_files` com `curl -sL -o /tmp/teste.mp4` e conferir com `ffprobe` que é um MP4 válido.

- [ ] **Step 6: Primeiro commit**

- Copiar a spec para `docs/design.md` e este plano para `docs/plano.md`.
- `.gitignore`: `node_modules/`, `cache/`, `modelos/`, `*.mp4`, `*.wav`, `lotes/*/trabalho/`, `lotes/*/videos/`, `lotes/*/quadros/`.
- `README.md` com 5 linhas sobre o que é o projeto e onde estão o design e o plano.

```bash
git add -A && git commit -m "docs: design e plano da máquina de histórias" && git push -u origin main
```

---

### Task 2: Esqueleto, configuração, HTTP e datas

**Files:**
- Create: `package.json`, `src/config.js`, `src/http.js`, `src/datas.js`
- Test: `test/http.test.js`, `test/datas.test.js`

**Interfaces:**
- Produces:
  - `CONFIG` (objeto congelado, valores abaixo).
  - `DIAS: string[]` (ordem de domingo a sábado).
  - `ErroExterno(servico, mensagem, {status, temporario, corpo})`.
  - `requisitarJson(url, {servico, metodo?, corpo?, fetch?, registrar?, tempoLimiteMs?}) → Promise<any>`.
  - `baixarArquivo(url, destino, {servico, fetch?}) → Promise<string>`.
  - `datasDoLote(dataEntrega: 'AAAA-MM-DD') → Record<dia,'AAAA-MM-DD'>`.

- [ ] **Step 1: `package.json`**

- `"name": "estudio-dez-historias"`, `"private": true`, `"type": "module"`, `"engines": {"node": ">=22"}`.
- Scripts: `"test": "node --test"`, `"validar": "node src/cli.js validar"`, `"lote": "node src/cli.js lote"`, `"quadros": "node src/cli.js quadros"`.
- Rodar `npm install @expo-google-fonts/montserrat@0.4.2`.

- [ ] **Step 2: `src/config.js` com estes valores exatos**

```js
export const DIAS = ['domingo', 'segunda', 'terca', 'quarta', 'quinta', 'sexta', 'sabado'];
export const CONFIG = Object.freeze({
  duracao: { minima: 61, alvoMin: 65, alvoMax: 90, maxima: 90 },
  ritmo: { palavrasPorSegundo: 2.6, ajusteMax: 0.08 },
  voz: { modelos: ['gemini-2.5-flash-preview-tts'], vozes: { mulher: 'Sulafat', homem: 'Algieba' }, taxa: 24000 },
  video: { largura: 1080, altura: 1920, qps: 30, crf: 23, taxaMax: '4M', tamanhoMaxMB: 50 },
  legenda: { fonte: 'Montserrat Black', tamanho: 92, corAtiva: '&H0042C5F5', maxPalavras: 3, maxCaracteres: 16, x: 540, y: 1050 },
  cenas: { duracaoMaxClipe: 7, semanasSemRepetir: 4 },
  postagem: { horario: '19:00', diaParte1: 'quarta', diaParte2: 'quinta' },
  trilha: { volume: 0.22 },
  proibidas: ['suicidio', 'se matar', 'estupro', 'abuso sexual', 'pedofil', 'cocaina', 'crack', 'overdose', 'esfaque', 'tiro na cabeca'],
});
```
Trocar `voz.modelos` pela lista achada na Task 1, Step 4.

- [ ] **Step 3: Escrever os testes que falham**

`test/datas.test.js`:
```js
test('datasDoLote: sábado 2026-12-05 posta de 06/12 a 12/12', () => {
  const d = datasDoLote('2026-12-05');
  assert.equal(d.domingo, '2026-12-06');
  assert.equal(d.quarta, '2026-12-09');
  assert.equal(d.sabado, '2026-12-12');
});
test('datasDoLote: recusa data que não é sábado', () => {
  assert.throws(() => datasDoLote('2026-12-04'), /sábado/);
});
```

`test/http.test.js` (com `fetch` falso):
- `requisitarJson` devolve o JSON quando o status é 200.
- Com 429, lança `ErroExterno` com `status === 429` e `temporario === true`.
- Com 500 duas vezes e depois 200, devolve o JSON (tenta de novo, com esperas `[0, 0]` no teste).
- `baixarArquivo` grava os bytes no destino e devolve o caminho.

- [ ] **Step 4: Rodar e ver falhar**

Run: `npm test`
Expected: FAIL (módulos não existem)

- [ ] **Step 5: Implementar**

- `src/http.js`: portar `jarvis/src/externo/http.js` do `sitede10k`, mas **sem o parâmetro de chave** e com `esperas` injetável. `baixarArquivo` usa `requisitar` + `writeFile` atômico (grava em `.tmp` e renomeia).
- `src/datas.js`: conta em UTC para não sofrer com fuso.

- [ ] **Step 6: Rodar e ver passar**

Run: `npm test`
Expected: PASS

- [ ] **Step 7: Commit**

```bash
git add -A && git commit -m "feat: esqueleto, configuração, http e datas do lote"
```

---

### Task 3: Histórias: esquema, validação do lote e `npm run validar`

**Files:**
- Create: `src/historia/esquema.js`, `src/historia/lote.js`, `src/cli.js` (só o comando `validar` por enquanto), `exemplos/lote-exemplo/*.json` (7 histórias válidas)
- Test: `test/esquema.test.js`, `test/lote.test.js`

**Interfaces:**
- Consumes: `CONFIG`, `DIAS` (Task 2).
- Produces:
  - Tipo `Historia` (formato abaixo).
  - `normalizar(texto) → string` (minúsculas, sem acento, sem pontuação, espaços simples).
  - `contarPalavras(texto) → number` (separa por espaço em branco: `texto.split(/\s+/).filter(Boolean)`; o mesmo corte vale para o roteiro da Task 11).
  - `textoNarrado(h) → string` (os trechos unidos com espaço).
  - `validarHistoria(h, {titulosUsados: Set<string>, ganchosUsados: Set<string>, palavrasPorSegundo}) → string[]`.
  - `lerLote(pasta) → Promise<{arquivo, historia}[]>` (em ordem de `DIAS`).
  - `validarLote(itens, opcoes) → string[]`.

Formato da `Historia` (um arquivo JSON por vídeo, com o nome `<dia>.json`):
```json
{
  "dia": "quarta",
  "parte": { "numero": 1, "total": 2 },
  "protagonista": "mulher",
  "titulo": "A chave do apartamento",
  "resumo": "Descobri que minha sogra tinha a chave do nosso apartamento.",
  "cenario": "familia",
  "tipo_gancho": "segredo",
  "tipo_reviravolta": "quem parecia vilão era vítima",
  "gancho_tela": "Minha sogra tinha a chave da minha casa",
  "tom": "Leia como um desabafo, voz contida, ficando indignada no final",
  "trechos": [{ "texto": "Eu nunca contei isso pra ninguém.", "cena": "keys on a wooden table" }],
  "legenda_post": "Você teria trocado a fechadura? Parte 2 amanhã",
  "hashtags": ["#historias", "#drama", "#relatos"],
  "clima_trilha": "tensa"
}
```
`parte` é `null` nas histórias completas.

Enums:
- `protagonista`: `mulher | homem`
- `cenario`: `familia | trabalho | vizinhos | relacionamento | amizade | heranca | casamento`
- `tipo_gancho`: `pergunta | frase_chocante | segredo | comeco_pelo_fim`
- `clima_trilha`: `calma | tensa | triste`

- [ ] **Step 1: Escrever os testes que falham (`test/esquema.test.js`)**

Usar uma `Historia` válida de base (`exemplos/lote-exemplo/domingo.json`) e mudar um campo por teste. Cada teste confere que `validarHistoria` devolve um array contendo um erro que casa com a regex:

| Mudança | Erro esperado |
|---|---|
| sem `titulo` | `/titulo/` |
| `cenario: "escola"` | `/cenario/` |
| 5 trechos | `/trechos/` (aceita de 6 a 20) |
| `cena: "praia ensolarada"` (não é ASCII simples) | `/cena/` (só `[a-z0-9 ,'-]`) |
| texto com 120 palavras e `palavrasPorSegundo: 2.6` | `/curto/` |
| texto com 260 palavras | `/longo/` (a faixa é `alvoMin*pps` a `alvoMax*pps` palavras, ou seja 169 a 234) |
| `gancho_tela` com 61 caracteres | `/gancho_tela/` (máximo 60) |
| `hashtags: ["#a", "#b"]` | `/hashtags/` (de 3 a 6, cada uma começa com `#` e não tem espaço) |
| um `—` em qualquer campo de texto | `/travessão/` |
| "Ela pensou em suicídio" num trecho | `/proibid/` (compara com `normalizar`) |
| `titulosUsados` contendo `normalizar(h.titulo)` | `/repetid/` |
| `parte: {numero: 3, total: 2}` | `/parte/` |

E um teste: a história válida de base devolve `[]`.

- [ ] **Step 2: Escrever os testes que falham (`test/lote.test.js`)**

Base: os 7 arquivos de `exemplos/lote-exemplo/`.
- `lerLote` devolve 7 itens na ordem de `DIAS`.
- `validarLote` do exemplo devolve `[]`.
- Com 6 itens: erro `/7 histórias/`.
- Com dois `segunda`: erro `/dia/`.
- Com a parte 1 em `terca`: erro `/quarta/`.
- Com as partes 1 e 2 de `titulo` diferente: erro `/mesmo título/`.
- Com 3 histórias completas de `cenario: "trabalho"`: erro `/cenario/` (máximo 2 por lote; o par de partes conta como 1).
- Com 3 `tipo_gancho: "pergunta"`: erro `/gancho/` (máximo 2; o par conta como 1).
- Duas histórias completas com o mesmo `titulo`: erro `/repetid/`. As partes 1 e 2 dividem o título sem erro.

- [ ] **Step 3: Rodar e ver falhar**

Run: `node --test test/esquema.test.js test/lote.test.js`
Expected: FAIL

- [ ] **Step 4: Escrever os 7 exemplos e implementar `esquema.js`, `lote.js` e `cli.js validar`**

- Os exemplos são histórias reais e boas, de 180 a 220 palavras, seguindo as regras da spec. Também servem de modelo para a sessão semanal.
- `node src/cli.js validar <pasta>`:
  - lê o histórico (Task 10; enquanto ela não existir, usa conjuntos vazios);
  - imprime `OK: lote válido` ou um erro por linha, no formato `<dia>: <erro>`;
  - sai com código 0 ou 1.

- [ ] **Step 5: Rodar e ver passar**

Run: `npm test && node src/cli.js validar exemplos/lote-exemplo`
Expected: PASS e `OK: lote válido`

- [ ] **Step 6: Commit**

```bash
git add -A && git commit -m "feat: formato das histórias e validação do lote"
```

---

### Task 4: Voz do Gemini, WAV e ajuste de ritmo

**Files:**
- Create: `src/voz/gemini.js`, `src/voz/ritmo.js`
- Test: `test/voz.test.js`, `test/ritmo.test.js`, `test/fixtures/gemini-tts-ok.json` (resposta gravada da Task 1, cortada para ~1 s de áudio)

**Interfaces:**
- Consumes: `requisitarJson`, `ErroExterno` (Task 2).
- Produces:
  - `ErroCotaVoz` (classe; mensagem "A cota grátis de voz do Gemini acabou por hoje.").
  - `gerarVoz({texto, tom, voz}, {modelos: string[], fetch?, registrar?}) → Promise<Buffer>` (PCM s16le, 24 kHz, mono).
  - `pcmParaWav(pcm: Buffer, taxa = 24000) → Buffer`.
  - `ajusteDeRitmo(duracao: number, cfg = {minima, maxima, ajusteMax}) → {acao: 'ok'} | {acao: 'ajustar', fator: number} | {acao: 'reescrever', faltam?: number, sobram?: number}`.

- [ ] **Step 1: Escrever os testes que falham**

`test/voz.test.js` (com `fetch` falso):
- **Corpo do pedido:** POST em `.../v1beta/models/<modelo>:generateContent` com:
  - `contents[0].parts[0].text === "<tom>:\n<texto>"`;
  - `generationConfig.responseModalities` igual a `["AUDIO"]`;
  - `generationConfig.speechConfig.voiceConfig.prebuiltVoiceConfig.voiceName === voz`;
  - **sem** cabeçalho de chave.
- **Sucesso:** com a fixture, devolve um `Buffer` igual ao base64 de `inlineData.data` decodificado.
- **Reserva:** o 1º modelo responde 404 e o 2º responde OK, então devolve o áudio do 2º.
- **Cota:** todos os modelos respondem 429, então lança `ErroCotaVoz`.
- **Sem áudio:** resposta 200 com `candidates[0].finishReason: "SAFETY"` e sem `inlineData`, então lança `ErroExterno` com mensagem que casa com `/não devolveu áudio/`. (Review Focus 1)
- **WAV:** `pcmParaWav(Buffer.alloc(48000), 24000)` tem 48044 bytes, começa com `RIFF`, tem `WAVE` no byte 8, e o byte rate no offset 28 vale 48000.

`test/ritmo.test.js` (Review Focus 5), com `cfg = {minima: 61, maxima: 90, ajusteMax: 0.08}`:
- `ajusteDeRitmo(70)` → `{acao:'ok'}`
- `ajusteDeRitmo(63)` → `{acao:'ok'}`
- `ajusteDeRitmo(60)` → `{acao:'ajustar', fator: 0.9375}` (60/64, a nova duração fica em 64 s)
- `ajusteDeRitmo(55)` → `{acao:'reescrever', faltam: 10}` (55/64 é menor que 0.92, então 65 - 55)
- `ajusteDeRitmo(94)` → `{acao:'ajustar', fator: 94/88}`
- `ajusteDeRitmo(100)` → `{acao:'reescrever', sobram: 12}` (100 - 88)

A regra: `ok` se `minima+2 ≤ d ≤ maxima`. Abaixo disso, o fator é `d/64`. Acima, o fator é `d/88`. Ajusta se `|1 - fator| ≤ ajusteMax`, senão pede reescrita.

- [ ] **Step 2: Rodar e ver falhar**

Run: `node --test test/voz.test.js test/ritmo.test.js`
Expected: FAIL

- [ ] **Step 3: Implementar `gemini.js` e `ritmo.js`**

- Tempo limite de 120 s por pedido.
- 404 passa para o próximo modelo. 429 também passa para o próximo; se todos derem 429, lança `ErroCotaVoz`.
- Qualquer outro erro sobe.

- [ ] **Step 4: Rodar e ver passar**

Run: `node --test test/voz.test.js test/ritmo.test.js`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat: voz do Gemini e ajuste de ritmo"
```

---

### Task 5: Tempo das palavras (Vosk e alinhamento)

**Files:**
- Create: `ferramentas/tempos_vosk.py`, `ferramentas/baixar-modelo.sh`, `src/tempos/reconhecer.js`, `src/tempos/alinhar.js`
- Test: `test/alinhar.test.js`, `test/reconhecer.test.js`

**Interfaces:**
- Consumes: `normalizar` (Task 3).
- Produces:
  - Tipo `Palavra = {palavra: string, inicio: number, fim: number}` (segundos).
  - `reconhecerPalavras(wav, {pastaModelo = 'modelos/vosk-model-small-pt-0.3', exec?}) → Promise<Palavra[] | null>`. Devolve `null` em qualquer falha.
  - `alinharPalavras(roteiro: string[], reconhecidas: Palavra[] | null, duracao: number) → Palavra[]`.
  - `temposProporcionais(roteiro: string[], inicio: number, fim: number) → Palavra[]`.

- [ ] **Step 1: `ferramentas/baixar-modelo.sh`**

Baixa `https://alphacephei.com/vosk/models/vosk-model-small-pt-0.3.zip` para `modelos/` e descompacta, mas só se a pasta ainda não existir. Rodar e conferir que `modelos/vosk-model-small-pt-0.3/am` existe. Rodar `pip install vosk==0.3.45`.

- [ ] **Step 2: `ferramentas/tempos_vosk.py <wav16k> <pastaModelo>`**

Lê o WAV mono de 16 kHz em blocos de 4000 quadros. Usa `KaldiRecognizer(model, 16000)` com `SetWords(True)`. Junta os `result` de `Result()` e `FinalResult()`. Imprime em stdout um JSON `[{"palavra", "inicio", "fim"}]` com as chaves `word`, `start` e `end` do Vosk.

- [ ] **Step 3: Escrever os testes que falham (`test/alinhar.test.js`)**

```js
const r = (palavra, inicio, fim) => ({ palavra, inicio, fim });
test('casamento perfeito usa os tempos reconhecidos e mantém a palavra do roteiro', () => {
  const s = alinharPalavras(['Eu', 'nunca,', 'contei.'], [r('eu', 0.1, 0.3), r('nunca', 0.35, 0.7), r('contei', 0.8, 1.2)], 2);
  assert.deepEqual(s.map((p) => p.palavra), ['Eu', 'nunca,', 'contei.']);
  assert.deepEqual(s.map((p) => p.inicio), [0.1, 0.35, 0.8]);
});
test('palavra mal reconhecida (substituição) pega o tempo dela', () => {
  const s = alinharPalavras(['minha', 'sogra', 'sabia'], [r('minha', 0, 0.3), r('sombra', 0.3, 0.7), r('sabia', 0.7, 1)], 1);
  assert.equal(s[1].inicio, 0.3);
});
test('palavra que o reconhecedor pulou é interpolada entre as vizinhas', () => {
  const s = alinharPalavras(['ela', 'tinha', 'a', 'chave'], [r('ela', 0, 0.2), r('tinha', 0.25, 0.5), r('chave', 0.7, 1)], 1);
  assert.ok(s[2].inicio >= 0.5 && s[2].fim <= 0.7);
});
test('sem reconhecimento, cai nos tempos proporcionais dentro da duração', () => {
  const s = alinharPalavras(['um', 'dois', 'tres'], null, 3);
  assert.equal(s[0].inicio, 0);
  assert.ok(Math.abs(s.at(-1).fim - 3) < 1e-9);
});
test('tempos nunca voltam para trás', () => { /* roteiro e reconhecidas fora de ordem; conferir inicio[i] >= inicio[i-1] */ });
```

`test/reconhecer.test.js`: com `exec` falso que falha, `reconhecerPalavras` devolve `null`. Com `exec` falso que imprime um JSON válido, devolve o array.

- [ ] **Step 4: Rodar e ver falhar**

Run: `node --test test/alinhar.test.js test/reconhecer.test.js`
Expected: FAIL

- [ ] **Step 5: Implementar**

- **`alinhar.js`:** alinhamento global por programação dinâmica sobre os tokens `normalizar`ados. Custo 0 para iguais, 1 para substituição e 1 para lacuna. Na volta pelo caminho:
  - pares (iguais ou substituídos) recebem os tempos reconhecidos;
  - palavras do roteiro sem par dividem o intervalo entre o `fim` da anterior e o `inicio` da próxima, proporcionalmente ao número de letras.

  No final, força a ordem crescente e prende os tempos em `[0, duracao]`.
- **`temposProporcionais`:** divide `[inicio, fim]` pelo número de letras de cada palavra.
- **`reconhecer.js`:**
  - converte o áudio para um WAV temporário com `ffmpeg -i <wav> -ar 16000 -ac 1 <tmp>`;
  - roda `python3 ferramentas/tempos_vosk.py <tmp> <pastaModelo>`;
  - faz `JSON.parse` do stdout;
  - devolve `null` em qualquer erro e registra o motivo no stderr.

- [ ] **Step 6: Rodar e ver passar**

Run: `node --test test/alinhar.test.js test/reconhecer.test.js`
Expected: PASS

- [ ] **Step 7: Conferir com áudio de verdade**

Gerar uma voz real de ~10 s (1 pedido de cota) com uma frase conhecida, rodar `reconhecerPalavras` e `alinharPalavras`, e imprimir as palavras com os tempos. Expected: todas as palavras do roteiro aparecem e os tempos sobem junto com a fala (conferir de ouvido 3 palavras com `ffplay -ss`). Guardar esse WAV em `test/fixtures/voz-curta.wav` para a Task 11.

- [ ] **Step 8: Commit**

```bash
git add -A && git commit -m "feat: tempo das palavras com Vosk e alinhamento ao roteiro"
```

---

### Task 6: Cenas do Pexels

**Files:**
- Create: `src/cenas/pexels.js`, `src/cenas/plano.js`
- Test: `test/pexels.test.js`, `test/plano.test.js`, `test/fixtures/pexels-busca.json` (resposta gravada da Task 1)

**Interfaces:**
- Consumes: `requisitarJson`, `baixarArquivo` (Task 2); `Palavra` (Task 5).
- Produces:
  - Tipo `VideoPexels = {id: number, url: string, duracao: number, arquivos: {link, largura, altura, tipo}[]}`.
  - `buscarVideos(consulta, {fetch?, registrar?}) → Promise<VideoPexels[]>`.
  - `escolherArquivo(video) → {link, largura, altura} | null`.
  - `pontuarVideo(video) → number`.
  - `escolherClipe(candidatos, {usados: Set<number>}) → VideoPexels | null`.
  - `CONSULTAS_RESERVA: Record<cenario, string>` e `RESERVA_GERAL = 'rain on window'`.
  - `planejarCenas(trechos, palavrasPorTrecho: Palavra[][], duracaoTotal, {duracaoMaxClipe = 7}) → {consulta, inicio, fim}[]`.
  - `obterClipes(plano, {cenario, usados: Set<number>, buscar, baixar, pastaCache = 'cache/clipes'}) → Promise<{arquivo, idPexels, inicio, fim}[]>`.

`CONSULTAS_RESERVA`:
- familia: `cozy kitchen interior`
- trabalho: `office desk night`
- vizinhos: `apartment hallway door`
- relacionamento: `phone screen hands`
- amizade: `coffee cups on table`
- heranca: `old house window`
- casamento: `wedding rings on table`

- [ ] **Step 1: Escrever os testes que falham**

`test/pexels.test.js`:
- **Pedido de busca:** GET em `https://api.pexels.com/videos/search?query=rain%20window&orientation=portrait&size=medium&per_page=15`, sem cabeçalho de chave. Mapeia a fixture para `VideoPexels`.
- **Escolha do arquivo:** `escolherArquivo` prefere o `video/mp4` vertical com altura entre 1280 e 1920, a mais próxima de 1920. Com só um arquivo horizontal, devolve `null`.
- **Pontuação:** `pontuarVideo` dá 10 pontos a menos quando o caminho da `url` contém alguma destas palavras: `woman, man, girl, boy, person, people, couple, face, portrait, child, kid, family, friends, businessman, lady, guy, teen`. A comparação é por palavra inteira separada por `-`, então `human` não conta como `man`.
- **Escolha do clipe:** `escolherClipe` ignora ids em `usados` e os vídeos sem arquivo válido, e desempata pela pontuação. Devolve `null` se não sobrar nenhum.

`test/plano.test.js`:
- 3 trechos com as palavras começando em 0.2 / 4.0 / 9.5 e duração total 20 dão `[{0,4.0},{4.0,9.5},{9.5,…}]`. O primeiro começa em 0 e o último termina em 20.
- O último trecho tem 10.5 s, mais que 7, e vira 2 cenas de 5.25 s com a mesma consulta.
- **`obterClipes` com `buscar` falso (Review Focus 2):** a consulta do trecho devolve `[]`, a reserva do cenário devolve vídeos já usados, e a `RESERVA_GERAL` devolve um válido. Então usa o da reserva geral e coloca o id em `usados`.
- Duas cenas do mesmo lote nunca recebem o mesmo id.

- [ ] **Step 2: Rodar e ver falhar**

Run: `node --test test/pexels.test.js test/plano.test.js`
Expected: FAIL

- [ ] **Step 3: Implementar**

- `obterClipes` guarda o resultado de cada consulta num `Map` durante o lote, para não buscar a mesma coisa duas vezes.
- Baixa para `cache/clipes/<id>.mp4` só se o arquivo ainda não existir.
- Se nem a reserva geral achar um clipe, lança erro "Não achei cena no Pexels para: <consulta>".

- [ ] **Step 4: Rodar e ver passar**

Run: `node --test test/pexels.test.js test/plano.test.js`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat: busca e escolha de cenas no Pexels"
```

---

### Task 7: Legenda ASS

**Files:**
- Create: `src/legenda/ass.js`
- Test: `test/ass.test.js`

**Interfaces:**
- Consumes: `Palavra` (Task 5), `CONFIG.legenda` (Task 2).
- Produces:
  - `tempoAss(segundos) → string`.
  - `escaparAss(texto) → string`.
  - `agruparPalavras(palavras: Palavra[], {maxPalavras, maxCaracteres}) → Palavra[][]`.
  - `gerarAss({palavras, gancho, parte: {numero, total} | null, duracao}, cfgLegenda) → string`.

- [ ] **Step 1: Escrever os testes que falham**

- `tempoAss(65.437) === '0:01:05.44'` e `tempoAss(0) === '0:00:00.00'`.
- `escaparAss('a {b} c\\d\ne')` não contém `{`, `}`, `\` nem `\n`. (Review Focus 3)
- `agruparPalavras`:
  - com 7 palavras curtas e `maxPalavras: 3`, devolve grupos de 3, 3 e 1;
  - fecha o grupo depois de uma palavra que termina em `.`, `!` ou `?`;
  - uma palavra sozinha com mais de `maxCaracteres` (ex.: `"inacreditavelmente"`) vira um grupo de 1, sem quebrar a palavra. (Review Focus 3)
- `gerarAss` com 4 palavras, gancho `"Minha sogra tinha a chave"`, `parte {1,2}` e duração 70:
  - o cabeçalho tem `PlayResX: 1080` e `PlayResY: 1920`;
  - tem um `Style: Legenda,Montserrat Black,92,` e um `Style: Gancho,`;
  - tem um `Dialogue` do gancho de `0:00:00.00` a `0:00:03.00`;
  - tem um `Dialogue` com `PARTE 1/2` até `0:01:10.00`;
  - tem um `Dialogue` de legenda por palavra, com o texto do grupo em MAIÚSCULAS e a palavra falada envolvida em `{\c&H0042C5F5&}`…`{\c&HFFFFFF&}`;
  - todos têm `{\pos(540,1050)}`.
- O primeiro `Dialogue` de cada grupo tem o efeito de surgir `\fscx80\fscy80\t(0,100,\fscx100\fscy100)`. Os seguintes não têm.
- O fim do `Dialogue` da última palavra de um grupo se estende até o início do grupo seguinte quando a pausa entre eles é menor que 0.3 s.
- Com `parte: null`, não sai nenhum `Dialogue` com `PARTE`.

- [ ] **Step 2: Rodar e ver falhar**

Run: `node --test test/ass.test.js`
Expected: FAIL

- [ ] **Step 3: Implementar `ass.js`**

Estilos:
- `Legenda`: branco `&H00FFFFFF`, contorno preto `&H00000000` com Outline 6 e Shadow 2, Alignment 5.
- `Gancho`: Montserrat Black 64, BorderStyle 3 com caixa `&H99000000`, Alignment 8, MarginV 300.
- `Parte`: Montserrat Black 44, Alignment 8, MarginV 200.

Também `WrapStyle: 0` e `ScaledBorderAndShadow: yes`.

- [ ] **Step 4: Rodar e ver passar**

Run: `node --test test/ass.test.js`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat: legenda ASS palavra por palavra"
```

---

### Task 8: Trilhas e fontes

**Files:**
- Create: `trilhas/*.mp3` (de 9 a 12 faixas), `trilhas/biblioteca.json`, `src/trilhas.js`, `fontes/` (link ou cópia do TTF)
- Test: `test/trilhas.test.js`

**Interfaces:**
- Produces:
  - Tipo `Faixa = {arquivo, clima, titulo, autor, licenca, credito: string | null}`.
  - `lerBiblioteca(caminho = 'trilhas/biblioteca.json') → Promise<Faixa[]>`.
  - `escolherTrilha(clima, biblioteca, semente: number) → Faixa`.
  - Constante `PASTA_FONTES = 'fontes'`.

- [ ] **Step 1: Montar a biblioteca**

Baixar do FreePD (domínio público, CC0) de 3 a 4 faixas instrumentais calmas para cada clima (`calma`, `tensa`, `triste`), sem vocal, com mais de 60 s. Ouvir o começo de cada uma com `ffprobe` (duração) e trechos. Converter para MP3 de 128k mono e guardar em `trilhas/`.

Se o FreePD não tiver faixas boas, usar o Incompetech (CC BY 4.0) com `credito: "Música: <título>, Kevin MacLeod (incompetech.com), licença CC BY 4.0"`.

Preencher o `biblioteca.json`.

- [ ] **Step 2: Fonte**

Copiar `node_modules/@expo-google-fonts/montserrat/900Black/Montserrat_900Black.ttf` para `fontes/` (conferir o caminho exato com `find node_modules/@expo-google-fonts/montserrat -name '*900Black*.ttf'`).

Run: `fc-scan --format '%{fullname}\n' fontes/Montserrat_900Black.ttf`
Expected: `Montserrat Black`

- [ ] **Step 3: Escrever o teste que falha**

- `escolherTrilha('tensa', bib, 0)` devolve uma faixa `tensa`.
- A mesma semente devolve a mesma faixa, e as sementes 0, 1 e 2 percorrem as faixas do clima em ordem.
- Um clima sem faixa cai em qualquer faixa.
- `lerBiblioteca()` do repositório tem pelo menos uma faixa por clima, e todo `arquivo` existe no disco.

- [ ] **Step 4: Rodar, implementar e ver passar**

Run: `node --test test/trilhas.test.js`
Expected: primeiro FAIL, depois PASS

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat: biblioteca de trilhas livres e fonte da legenda"
```

---

### Task 9: Montagem e conferência do vídeo

**Files:**
- Create: `src/montagem/ffmpeg.js`, `src/montagem/verificar.js`
- Test: `test/ffmpeg.test.js`, `test/verificar.test.js`

**Interfaces:**
- Consumes: `CONFIG.video`, `CONFIG.trilha` (Task 2); a saída de `obterClipes` (Task 6); `PASTA_FONTES` (Task 8).
- Produces:
  - `montarArgs({clipes: {arquivo, inicio, fim}[], voz, fatorRitmo, trilha, ass, saida, duracao, preset = 'medium'}, cfgVideo, cfgTrilha) → string[]`.
  - `renderizar(args, {exec?}) → Promise<void>`.
  - `inspecionarVideo(arquivo) → Promise<{duracao, largura, altura, tamanhoMB, temAudio}>`.
  - `conferirVideo(info, cfg) → string[]`.
  - `extrairQuadros(arquivo, pasta, tempos = [0.5, 15, 40]) → Promise<string[]>`.

- [ ] **Step 1: Escrever os testes que falham (`test/ffmpeg.test.js`, só montando os argumentos)**

Com 3 clipes (0 a 4, 4 a 9.5, 9.5 a 20), `fatorRitmo: 1` e `duracao: 20`, os argumentos:
- têm 3 entradas `-stream_loop -1 -i <clipe>`, depois `-i <voz>`, depois `-stream_loop -1 -i <trilha>`;
- o `-filter_complex` contém:
  - `crop=1080:1920`, `trim=duration=4`, `trim=duration=5.5` e `trim=duration=10.5`;
  - `concat=n=3:v=1:a=0`;
  - `ass=` com `fontsdir=fontes`;
  - `volume=0.22`, `sidechaincompress`, `amix=inputs=2:duration=first`;
  - `loudnorm=I=-14:TP=-1.5:LRA=11`;
- **não** contém `atempo` (porque o fator é 1);
- terminam com `-c:v libx264`, `-crf 23`, `-maxrate 4M`, `-pix_fmt yuv420p`, `-c:a aac`, `-b:a 160k`, `-movflags +faststart`, `-t 20` e a saída.

Com `fatorRitmo: 0.9375`, o filtro contém `atempo=0.9375`.

`test/verificar.test.js` (`conferirVideo` com objetos `info`):
- `{duracao: 70, largura: 1080, altura: 1920, tamanhoMB: 30, temAudio: true}` devolve `[]`.
- Com `duracao: 60.5`, o erro casa com `/duração/`.
- Com `tamanhoMB: 51`, o erro casa com `/MB/`.
- Com `altura: 1080`, o erro casa com `/1080 x 1920/`.
- Com `temAudio: false`, o erro casa com `/áudio/`.

- [ ] **Step 2: Rodar e ver falhar**

Run: `node --test test/ffmpeg.test.js test/verificar.test.js`
Expected: FAIL

- [ ] **Step 3: Implementar**

Cadeia de cada clipe `i`, com `d = fim - inicio`:
```
scale=1188:2112:force_original_aspect_ratio=increase,crop=1188:2112,crop=1080:1920:(in_w-out_w)/2:(in_h-out_h)*t/<d>,trim=duration=<d>,setpts=PTS-STARTPTS,fps=30,setsar=1,eq=brightness=-0.07:saturation=0.9
```

Áudio:
- a voz passa por `aresample=48000` (e `atempo` se precisar) e por `asplit` em duas saídas;
- a trilha passa por `aresample=48000,volume=0.22`, depois por `sidechaincompress=threshold=0.03:ratio=10:attack=15:release=350` com uma das saídas da voz como sinal de controle;
- `amix=inputs=2:duration=first:normalize=0`;
- `loudnorm=I=-14:TP=-1.5:LRA=11`.

Outras regras:
- `renderizar` usa `spawn('ffmpeg', ['-y', '-hide_banner', '-loglevel', 'error', ...args])`. Em caso de falha, lança erro com as 20 últimas linhas do stderr.
- `inspecionarVideo` usa `ffprobe -v error -show_format -show_streams -of json`.
- `conferirVideo` aceita duração de 61 a 91, exige 1080 x 1920, no máximo `tamanhoMaxMB` e com áudio.

- [ ] **Step 4: Rodar e ver passar**

Run: `node --test test/ffmpeg.test.js test/verificar.test.js`
Expected: PASS

- [ ] **Step 5: Renderização de fumaça**

Gerar 2 clipes falsos com `ffmpeg -f lavfi -i testsrc2=s=1920x1080:d=5`, gerar uma voz falsa de 8 s com `sine`, gerar um ASS com `gerarAss` e renderizar com `preset: 'ultrafast'`.

Expected:
- `inspecionarVideo` dá 1080 x 1920 com áudio;
- rodando com `-loglevel verbose`, o stderr mostra `fontselect: (Montserrat Black` apontando para `fontes/Montserrat_900Black.ttf`, o que prova que a fonte foi achada.

- [ ] **Step 6: Commit**

```bash
git add -A && git commit -m "feat: montagem do vídeo no ffmpeg e conferência"
```

---

### Task 10: Histórico e texto do lote

**Files:**
- Create: `src/historico.js`, `src/texto-lote.js`
- Test: `test/historico.test.js`, `test/texto-lote.test.js`

**Interfaces:**
- Consumes: `Historia`, `normalizar` (Task 3); `datasDoLote` (Task 2); `Faixa` (Task 8).
- Produces:
  - Tipo `Historico = {historias: {lote, dia, titulo, resumo, gancho_tela, cenario, tipo_gancho, tipo_reviravolta}[], clipes: {id, lote}[], ritmo: {palavras, segundos}[]}`.
  - `lerHistorico(caminho = 'historico/historico.json') → Promise<Historico>` (vazio se o arquivo não existir).
  - `salvarHistorico(caminho, h) → Promise<void>` (atômico).
  - `registrarLote(h, {lote, historias, clipes: number[]}) → Historico` (puro).
  - `clipesRecentes(h, lote, semanas = 4) → Set<number>`.
  - `usados(h) → {titulosUsados: Set<string>, ganchosUsados: Set<string>}` (normalizados).
  - `registrarRitmo(h, {palavras, segundos}) → Historico` (guarda as 20 últimas amostras).
  - `palavrasPorSegundo(h, padrao) → number`.
  - `gerarTextoLote({lote, itens: {historia, arquivo, data, duracao}[], horario, creditos: string[]}) → string`.

- [ ] **Step 1: Escrever os testes que falham**

`test/historico.test.js`:
- `lerHistorico` de um caminho que não existe devolve `{historias: [], clipes: [], ritmo: []}`.
- `registrarLote` não altera a entrada, adiciona 7 histórias com `lote` e adiciona os clipes com `lote`.
- `clipesRecentes(h, '2026-12-05')`:
  - inclui um clipe do lote `2026-11-14` (3 semanas antes);
  - não inclui um clipe do lote `2026-10-31` (5 semanas antes).
- `registrarRitmo` 25 vezes guarda só as 20 últimas.
- `palavrasPorSegundo` com as amostras `{200, 80}` e `{180, 72}` dá `2.5`; sem amostras, devolve o padrão.
- Salvar e ler de volta dá o mesmo objeto.

`test/texto-lote.test.js`, com 7 itens de exemplo, lote `2026-12-05` e horário `19:00`:
- contém `# Lote de 05/12/2026`;
- contém `### Domingo, 06/12 às 19:00` e `### Quarta, 09/12 às 19:00 (Parte 1 de 2)`;
- contém, para cada vídeo, o nome do arquivo e um bloco de código com `legenda_post` seguido das hashtags separadas por espaço;
- contém a linha exata: `Ligue "Conteúdo gerado por IA" em "Mais opções" antes de agendar.`;
- contém os passos curtos para agendar no TikTok Studio pelo computador;
- contém os créditos quando `creditos` não está vazio;
- não contém `—` nem `–`.

- [ ] **Step 2: Rodar e ver falhar**

Run: `node --test test/historico.test.js test/texto-lote.test.js`
Expected: FAIL

- [ ] **Step 3: Implementar**

Datas no formato brasileiro (`DD/MM` e `DD/MM/AAAA`). Nomes dos dias com acento e maiúscula: Domingo, Segunda, Terça, Quarta, Quinta, Sexta, Sábado.

- [ ] **Step 4: Rodar e ver passar**

Run: `node --test test/historico.test.js test/texto-lote.test.js`
Expected: PASS

- [ ] **Step 5: Ligar o histórico ao `validar`**

Em `cli.js validar`, usar `usados(lerHistorico())` e `palavrasPorSegundo(h, CONFIG.ritmo.palavrasPorSegundo)`. Rodar `npm test && node src/cli.js validar exemplos/lote-exemplo`. Expected: PASS e `OK: lote válido`.

- [ ] **Step 6: Commit**

```bash
git add -A && git commit -m "feat: histórico, calibração do ritmo e texto do lote"
```

---

### Task 11: Orquestrador `npm run lote` (retomável)

**Files:**
- Create: `src/lote/executar.js`; completar `src/cli.js` com os comandos `lote` e `quadros`
- Test: `test/executar.test.js`

**Interfaces:**
- Consumes: tudo das Tasks 2 a 10.
- Produces:
  - `executarLote(pasta, deps, {apenas?: string[], preset?: string}) → Promise<{codigo: 0 | 2 | 3, prontos: string[], faltando: string[], reescrever: {dia, faltam?, sobram?}[]}>`.
  - `deps = {gerarVoz, reconhecerPalavras, buscarVideos, baixarArquivo, renderizar, inspecionarVideo}`, com os módulos reais por padrão.

Arquivos de trabalho por dia, em `lotes/<data>/trabalho/<dia>/`:
- `voz.wav`
- `ritmo.json` (`{duracaoOriginal, fator}`)
- `palavras.json`
- `clipes.json`
- `legenda.ass`

Saídas:
- vídeos em `lotes/<data>/videos/<n>-<dia>.mp4`, com `n` de 1 a 7 na ordem de `DIAS`;
- `lotes/<data>/lote.md`;
- `lotes/<data>/reescrever.json` quando precisar.

Cada etapa só roda se o arquivo dela não existir.

Fluxo de cada dia:
1. Voz: `gerarVoz` com a voz de `CONFIG.voz.vozes[protagonista]` e `pcmParaWav`.
2. `registrarRitmo` com as palavras e a duração.
3. `ajusteDeRitmo`. Se der `reescrever`, apagar o `voz.wav`, anotar o dia em `reescrever` e seguir para o próximo dia.
4. Palavras: `reconhecerPalavras` e `alinharPalavras`. O roteiro é a lista de palavras de todos os trechos em ordem, com o mesmo corte de `contarPalavras`. A duração usada é `duracaoOriginal / fator`, e os tempos das palavras também são divididos pelo `fator`.
5. Cenas: `planejarCenas` e `obterClipes`, com `usados` começando em `clipesRecentes`. O `palavrasPorTrecho` vem de fatiar as palavras alinhadas pelo número de palavras de cada trecho. A trilha é `escolherTrilha(clima_trilha, biblioteca, índice do dia em DIAS)`.
6. Legenda: `gerarAss`.
7. Montagem: `montarArgs`, `renderizar`, `inspecionarVideo` e `conferirVideo`. Se a conferência falhar, apagar o MP4 e lançar erro.

Ao terminar todos os dias:
- `ErroCotaVoz` para de pedir voz e marca os dias restantes como `faltando` (código 2).
- Com `reescrever` não vazio, grava `reescrever.json` (código 3).
- Com os 7 vídeos prontos, grava `lote.md` e chama `registrarLote` e `salvarHistorico` (código 0).

O histórico de ritmo é salvo sempre.

- [ ] **Step 1: Escrever os testes que falham (`test/executar.test.js`)**

Os testes usam `deps` falsos:
- `gerarVoz` devolve o PCM de `test/fixtures/voz-curta.wav` repetido até 66 s e conta as chamadas;
- `buscarVideos` devolve a fixture do Pexels;
- `baixarArquivo` copia um clipe `testsrc2` de 5 s gerado no `before`;
- `renderizar` real com `preset: 'ultrafast'` só no teste de ponta a ponta. Nos outros, `renderizar` e `inspecionarVideo` são falsos.

Testes:
- **De ponta a ponta:** com `apenas: ['domingo']` numa cópia de `exemplos/lote-exemplo` em pasta temporária, gera `videos/1-domingo.mp4`, e `inspecionarVideo` real dá 1080 x 1920 com duração entre 61 e 91.
- **Retomada (Review Focus 4):** com `gerarVoz` falso que lança `ErroCotaVoz` a partir da 4ª chamada, a 1ª execução devolve `codigo 2`, 3 prontos e 4 faltando. A 2ª execução, com um `gerarVoz` que funciona, faz **exatamente 4** chamadas de voz e devolve `codigo 0`.
- **Reescrita:** `gerarVoz` falso devolve 50 s de áudio para `segunda`, então o resultado é `codigo 3`, `reescrever` tem `{dia: 'segunda', faltam: 15}`, o `trabalho/segunda/voz.wav` não existe e o `reescrever.json` foi gravado.
- **Fim do lote:** quando tudo fica pronto, `lote.md` existe e `historico/historico.json` (num caminho temporário injetado) ganhou 7 histórias e os ids dos clipes.

- [ ] **Step 2: Rodar e ver falhar**

Run: `node --test test/executar.test.js`
Expected: FAIL

- [ ] **Step 3: Implementar `executar.js` e os comandos da CLI**

- `npm run lote -- <pasta>`:
  - valida antes, e sai com 1 se o lote for inválido;
  - imprime uma linha por dia, por exemplo `domingo: pronto (72 s, 31 MB)`;
  - sai com o `codigo`;
  - no código 2, imprime "A cota de voz acabou. Rode de novo amanhã: npm run lote -- <pasta>".
- `npm run quadros -- <pasta>` chama `extrairQuadros` para cada vídeo em `lotes/<data>/quadros/`.

- [ ] **Step 4: Rodar e ver passar**

Run: `npm test`
Expected: PASS (todos)

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat: execução retomável do lote"
```

---

### Task 12: Guias da sessão semanal

**Files:**
- Create: `guia/roteiro.md`, `guia/sessao-semanal.md`
- Test: `test/guias.test.js`

**Interfaces:**
- Consumes: o formato da `Historia` (Task 3) e os códigos de saída de `npm run lote` (Task 11).

- [ ] **Step 1: Escrever o teste que falha**

`test/guias.test.js`:
- os dois arquivos existem;
- nenhum contém `—` nem `–`;
- `roteiro.md` cita cada valor de todos os enums da Task 3;
- `sessao-semanal.md` cita `npm run validar`, `npm run lote`, `npm run quadros`, os códigos `2` e `3`, `SendUserFile` e `git push origin main`.

- [ ] **Step 2: Escrever `guia/roteiro.md`**

Deve cobrir:
- **Narração:** em 1ª pessoa pelo protagonista, como relato real, em português falado do Brasil.
- **Estrutura:** gancho na 1ª frase (até 3 s), contexto curto, escalada, reviravolta e fecho com uma pergunta que puxe comentários.
- **Tamanho:** a faixa de palavras que o `validar` informa (de 169 a 234 com 2.6 palavras por segundo).
- **Trechos:** de 1 a 3 frases cada, com `cena` em inglês descrevendo **objetos, lugares, mãos, costas ou silhuetas**. Nunca uma pessoa de rosto visível no papel de vilão (licença do Pexels).
- **Nomes:** sempre inventados e comuns. Nada de empresa, cidade pequena ou pessoa real.
- **Proibido:** violência explícita, sexo, autolesão, menores em risco, drogas e ódio.
- **Variação:** dentro do lote (no máximo 2 por cenário e 2 por tipo de gancho) e em relação ao histórico.
- **História em 2 partes:** a parte 1 na quarta termina em suspense e diz "parte 2 amanhã". A parte 2 na quinta começa com uma recapitulação de 1 ou 2 frases e as duas usam o mesmo `titulo`.
- **Post:** `legenda_post` com até 150 caracteres terminando em pergunta, e de 3 a 6 hashtags (`#historias #drama #relatos` mais as do tema).
- **Estilo:** sem travessão.
- **Modelo:** aponta para `exemplos/lote-exemplo/` como referência.

- [ ] **Step 3: Escrever `guia/sessao-semanal.md`**

Passo a passo para a sessão aberta pela tarefa agendada:
1. Conferir se o repositório `Isaque-novaes/estudio-dez-historias` está clonado. Se não estiver, usar `add_repo` e clonar. Depois, `git checkout main && git pull`.
2. A pasta do lote é `lotes/<data do sábado de hoje>/`, com o fuso de Brasília.
3. Ler `guia/roteiro.md` e `historico/historico.json`, e escrever os 7 JSON.
4. Rodar `npm run validar -- <pasta>` e corrigir até sair `OK`.
5. Rodar `npm run lote -- <pasta>`:
   - **Código 3:** reescrever os trechos dos dias em `reescrever.json`, acrescentando ou tirando cerca de 2.6 palavras por segundo, e rodar de novo (no máximo 2 rodadas).
   - **Código 2:** seguir para a entrega com o que ficou pronto e usar `send_later` para amanhã às 9h ("Termine o lote <pasta> com npm run lote e entregue o que faltar").
6. Rodar `npm run quadros -- <pasta>` e olhar os quadros com Read: a legenda tem que estar legível e a cena tem que combinar. Se algum estiver ruim, apagar `trabalho/<dia>/clipes.json` e o vídeo daquele dia e rodar de novo.
7. Entregar: `SendUserFile` com os MP4 e o `lote.md`, `status: "proactive"`, `display: "attach"`.
8. Salvar: `git add historico lotes/<data>/*.json lotes/<data>/lote.md`, commit "lote <data>" e `git push origin main`. O usuário autorizou esse push no design aprovado em 2026-11-30, só para esses arquivos.
9. Mensagem final em até 5 linhas: quantos vídeos foram entregues, o lembrete de baixar hoje e de agendar no TikTok Studio seguindo o `lote.md`, e qualquer problema.

- [ ] **Step 4: Rodar e ver passar**

Run: `node --test test/guias.test.js`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "docs: guias de roteiro e da sessão semanal"
```

---

### Task 13: Lote de teste real e aprovação do visual

Etapa com o usuário. Nenhuma tarefa agendada é ligada antes da aprovação dele.

- [ ] **Step 1: Script de preparo do ambiente**

Rodar a partir da pasta-mãe dos repositórios, e conferir que cada passo funciona:
```bash
if [ -d estudio-dez-historias ]; then (cd estudio-dez-historias && npm ci && pip install vosk==0.3.45 && bash ferramentas/baixar-modelo.sh); fi
```
Depois, `update_environment` no ambiente `estudio-dez-historias` com esse `setup_script` (`script_change: "adds a setup script"`), dizendo antes ao usuário o que ele instala.

- [ ] **Step 2: Gerar um lote real**

Seguir `guia/sessao-semanal.md` dos passos 2 a 6 com a data do próximo sábado.

Expected:
- 7 vídeos que passam em `conferirVideo`;
- o tamanho de cada um anotado;
- a legenda alinhada com a fala (assistir pelo menos 2 vídeos inteiros com atenção à sincronia).

- [ ] **Step 3: Mostrar ao usuário**

`SendUserFile` com 2 vídeos (um de mulher e um de homem) e o `lote.md`. Perguntar com `AskUserQuestion`:
- se aprova a fonte e as cores da legenda;
- se aprova o volume da trilha;
- se aprova as vozes `Sulafat` e `Algieba`.

Ajustar o `CONFIG` com as respostas e renderizar de novo até aprovar.

- [ ] **Step 4: Conferir os riscos da spec**

- O `SendUserFile` aceitou os arquivos de cerca de 50 MB? Se não, baixar `taxaMax` para `3M` e testar de novo.
- O alinhamento ficou dentro de 0,15 s no olho? Se não, falar com o usuário.

- [ ] **Step 5: Commit do lote de teste**

```bash
git add historico lotes && git commit -m "lote de teste aprovado" && git push origin main
```

---

### Task 14: Tarefa agendada de sábado

- [ ] **Step 1: Criar a tarefa**

`mcp__claude-code-remote__create_trigger` com:
- `name: "Lote semanal de histórias"`
- `cron_expression: "CRON_TZ=America/Sao_Paulo 42 7 * * 6"`
- `create_new_session_on_fire: true`
- `environment_id`: o do ambiente `estudio-dez-historias`
- `notifications: {push: true}`
- `initiation: "human_request"`

Prompt:
```
Gere e entregue o lote semanal de histórias do Estúdio Dez para o TikTok. Siga exatamente guia/sessao-semanal.md do repositório Isaque-novaes/estudio-dez-historias (clone o repositório se ele não estiver na sessão). O dono do repositório aprovou este fluxo em 2026-11-30, incluindo o push na branch main apenas de historico/ e lotes/<data>/ (arquivos .json e lote.md). Não poste nada em nenhuma rede social.
```

- [ ] **Step 2: Disparar uma vez para testar**

`fire_trigger`, depois `list_events` da sessão criada até ela terminar.

Expected:
- o lote é entregue com `SendUserFile`;
- `git log origin/main` mostra o commit "lote <data>";
- o usuário recebeu o aviso no celular (perguntar a ele).

- [ ] **Step 3: Se a sessão disparada não puder fazer push na main**

Plano B:
- `delete_trigger`;
- `create_session` com `source_url` do repositório, `outcome_branch: "main"` e um prompt que explique o papel da sessão ("você é a sessão do lote semanal; a cada mensagem de sábado, siga guia/sessao-semanal.md");
- `create_trigger` com `persistent_session_id` dessa sessão e o mesmo cron.

Testar de novo com `fire_trigger`.

- [ ] **Step 4: Dizer ao usuário que está ligado**

Em poucas linhas:
- o primeiro lote chega no próximo sábado às 7h42;
- como agendar seguindo o `lote.md`;
- que os vídeos somem do app depois de um tempo.
