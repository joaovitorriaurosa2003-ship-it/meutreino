# MeuTreino

App de treino (academia e cardio) de João Vitor Riau Rosa, com painel do treinador e área do atleta. Arquivo único em HTML, login com usuário e senha (o administrador entra com Google), dados no Firestore, instalável no celular (PWA). Publicado em meutreino.joaorosapsi.com.br via GitHub Pages.

Enquanto o Firebase não estiver configurado, o app funciona em **modo local** (dados salvos só no navegador).

## 1. Firebase (já configurado)

Projeto `meutreino-324ac`: login com Google (administrador) e com e-mail/senha (usuários) ativos, domínio autorizado, Firestore em São Paulo com as regras do `firestore.rules` publicadas, e configuração já colada no `index.html`.

### Para recriar do zero

1. Acesse console.firebase.google.com e clique em **Adicionar projeto**. Nome: `meutreino`.
2. **Authentication** > Começar > **Método de login** > ative **Google** e **E-mail/senha**.
3. **Authentication** > Configurações > **Domínios autorizados** > adicione `meutreino.joaorosapsi.com.br`.
4. **Firestore Database** > Criar banco de dados > modo de produção > região `southamerica-east1` (São Paulo).
5. Em **Firestore > Regras**, cole o conteúdo do arquivo `firestore.rules` e publique.
6. **Configurações do projeto** (engrenagem) > Seus apps > ícone **</>** (Web) > registre o app `MeuTreino`.
7. Copie o objeto `firebaseConfig` e cole no `index.html`, no lugar da linha que começa com `const FB_CONFIG={apiKey:"COLE_AQUI"`.

## 2. Publicar no GitHub Pages

1. Crie o repositório **privado** `meutreino` na conta `joaovitorriaurosa2003-ship-it`.
2. Envie todos os arquivos desta pasta.
3. **Settings > Pages** > Source: branch `main`, pasta `/ (root)`. O arquivo `CNAME` já define o domínio.
4. No DNS do `joaorosapsi.com.br`, crie um registro **CNAME**: nome `meutreino`, valor `joaovitorriaurosa2003-ship-it.github.io`.
5. Depois que o certificado sair, marque **Enforce HTTPS**.

Observação: GitHub Pages com repositório privado exige plano GitHub Pro.

## 3. Instalar no celular

O app é um PWA: instala direto do navegador, sem loja.

- **Android (Chrome):** abra meutreino.joaorosapsi.com.br, toque em **Instalar** no aviso da tela Hoje, ou nos três pontos > **Instalar app**.
- **iPhone (Safari):** abra o endereço no Safari > **Compartilhar** > **Adicionar à Tela de Início**.

Depois de instalado, abre em tela cheia, tem atalhos (toque longo no ícone: Treino de hoje, Registrar peso) e funciona sem internet, sincronizando quando a conexão volta.

Arquivos do PWA: `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`.

## Perfis e acesso

- **Administrador** (joaovitorriaurosa2003@gmail.com): entra com Google ("Sou o administrador: entrar com Google"). Cadastra treinadores na aba **Equipe** (nome, usuário e senha provisória), gera nova senha, bloqueia ou remove. Vê todos os atletas e edita qualquer treino da biblioteca.
- **Treinador**: entra com **usuário e senha**, sem Google. Cadastra os próprios atletas (o app cria o usuário e a senha provisória do atleta), monta e gera treinos, define a semana e acompanha o progresso. Só vê os atletas que cadastrou.
- **Meu treino (treinador)**: no topo da tela Atletas, o card **Meu treino** cria e abre o treino do próprio treinador. Dentro dele, o botão **Meus atletas** volta para o painel. O link "Montar minha semana e meus treinos" abre o próprio perfil como se fosse um atleta, para atribuir treinos da biblioteca.
- **Atleta**: entra com **usuário e senha** que o treinador enviou. Vê a semana e os treinos, registra cargas, cardio e medidas. Não edita os treinos.
- **Primeiro acesso**: com a senha provisória, o app obriga a criar uma senha própria (mínimo 6 caracteres). Depois dá para trocar em Ajustes > **Trocar minha senha**.
- **Esqueci a senha**: o treinador (para atletas) ou o administrador (para treinadores) toca em **Gerar nova senha**. A senha antiga para de funcionar na hora e o app mostra uma mensagem pronta para enviar.
- **Biblioteca compartilhada**: todo treino de qualquer treinador fica visível para todos. Só o autor (ou o administrador) edita; os outros atribuem ou copiam.

## Estrutura dos dados

```
logins/{usuario}               email técnico (usuario@meutreino.joaorosapsi.com.br ou usuario.vN@...), uid, papel, ver, ativo, nome
contas/{uid}                   user, papel (treinador | atleta), trocar (precisa criar senha)
treinadores/{usuario}          nome, ativo, criado
treinos/{id}                   nm, ex[], gen, autorUser, autorNome, criado, atualizado
atletas/{usuario}              nome, nascimento, altura, obs, treinadorUser, perfil{...}, inicio, agenda[7], treinos[], rascunho, ultimo{ts,nm}
atletas/{usuario}/historico    date, nm, k, det[] (cargas) ou mod, min (cardio), ts
atletas/{usuario}/medidas      date, peso, cintura, ts
atletas/admin                  treino pessoal do administrador
```

O e-mail técnico nunca recebe mensagens: serve só para o Firebase Auth. Ao gerar nova senha, o app cria uma conta nova (`.v2`, `.v3`...) ligada ao mesmo usuário e desliga a anterior, então nenhum dado se perde.

As regras em `firestore.rules` garantem: o administrador (Google) pode tudo; treinador só lê e grava os atletas dele e os próprios treinos da biblioteca; atleta só lê o próprio cadastro e grava rascunho, perfil, início, último treino, histórico e medidas; contas antigas (substituídas por nova senha) perdem o acesso.

Na primeira entrada do administrador depois desta versão, os cadastros antigos (por e-mail Google) são convertidos para usuários. Treinadores antigos aparecem em Equipe com o botão **Criar acesso**.

## Fisioterapia

O MeuTreino tem um painel de fisioterapia no mesmo app e no mesmo cadastro de clientes: um aluno pode ter treinador e fisioterapeuta ao mesmo tempo.

### Perfis
- **Administrador**: cadastra fisioterapeutas em **Equipe** (nome, CREFITO, usuário e senha provisória), gera nova senha, bloqueia ou remove. Em Ajustes, **Abrir painel da fisioterapia**. Vê todos os pacientes, escolhe o fisioterapeuta responsável e o treinador de cada um, e usa **Vincular aluno do MeuTreino à fisioterapia** para levar um aluno de treino para a fisioterapia.
- **Fisioterapeuta**: entra com usuário e senha e cai direto no painel. Cadastra os próprios pacientes (o app cria o usuário e a senha do paciente) e só vê esses pacientes. Não vê os treinos de academia de quem não é paciente dele.
- **Paciente**: entra com usuário e senha e vê a aba **Fisio** com o protocolo de casa, fotos dos exercícios e vídeos. Marca o que fez e a dor depois. Se também tiver treinador, vê a aba Fisio junto com o treino.
- O **treinador** não vê nenhum dado clínico da fisioterapia.

### Ficha do paciente (abas em cartões)
- **Resumo**: queixa e diagnóstico, gráfico da dor nas sessões, protocolo ativo com adesão em casa, amplitudes articulares e botão de **relatório para imprimir ou salvar em PDF**.
- **Avaliação**: anamnese, dor (EVA 0 a 10, local e característica), testes especiais, força pela escala de Oxford, funcionalidade, diagnóstico cinético-funcional, objetivos e conduta.
- **Postural**: quatro vistas (anterior, posterior e laterais) com câmera com grade e linha de prumo, temporizador de 3 ou 10 s, ou foto da galeria. No editor, marque **nivelamento** (inclinação em relação ao horizontal, ex.: ombros), **alinhamento vertical** e **ângulos** de 3 pontos. Achados por vista e **comparação** com a avaliação anterior.
- **Goniometria**: 23 movimentos com referência AAOS. Três jeitos de medir: **IA ao vivo** (detecção de pose MediaPipe, roda no aparelho, guarda o ângulo máximo), **por foto** (3 pontos à mão ou marcados pela IA, ajustáveis) e **valor manual**. Histórico com gráfico e % da referência.
- **Protocolos**: exercícios da biblioteca (com foto) ou livres, séries, repetições, carga, descanso, orientação e **vídeo** gravado no app (até 30 s) ou da galeria (até 20 MB). Encerrar, reativar, salvar como modelo.
- **Evolução**: sessões no formato SOAP, dor no início e no fim, condutas.

### Biblioteca de protocolos
Seis modelos prontos (entorse de tornozelo, lombalgia, dor patelofemoral, manguito rotador, pós-operatório de LCA e cervicalgia) e os modelos criados pela equipe. Todos os fisioterapeutas usam; só o autor edita.

### Estrutura dos dados da fisioterapia
```
fisios/{usuario}                         nome, crefito, ativo, criado
fisio_modelos/{id}                       nome, fase, objetivo, freq, ex[], autorUser, autorNome
atletas/{usuario}                        + fisioUser, fisioNome, fisioProt, fisioUlt, sexo, telefone, profissao, dominancia
atletas/{usuario}/fisio_avaliacoes       anamnese, dor, testes, força, diagnóstico
atletas/{usuario}/fisio_posturais        vistas{ant,pos,ld,le}: foto, thumb, shapes, medidas, achados
atletas/{usuario}/fisio_fotos            img (JPEG comprimido, uma foto por documento)
atletas/{usuario}/fisio_medidas          mov, lado, valor, metodo (ia | foto | manual), thumb
atletas/{usuario}/fisio_protocolos       nome, fase, freq, inicio, fim, ativo, ex[] (com midia)
atletas/{usuario}/fisio_midia/{id}       vídeo: mime, partes, bytes  +  /partes/{n} (pedaços de 700 kB)
atletas/{usuario}/fisio_evolucoes        data, evaA, evaD, tecnicas, s, o, a, p
atletas/{usuario}/fisio_registros        o que o paciente fez em casa: data, prot, feitos[], eva, obs
```
Fotos e vídeos ficam no próprio Firestore (sem Firebase Storage e sem plano pago). No plano gratuito são 1 GB: dá para centenas de vídeos curtos. Se crescer muito, dá para migrar os vídeos para o Storage.

**Depois de publicar esta versão, cole o novo `firestore.rules` em Firestore > Regras e publique**, senão o painel da fisioterapia não consegue ler nem gravar.

## Biblioteca de exercícios (`exercicios.json`)

782 exercícios da Free Exercise DB (domínio público, Unlicense), com nomes traduzidos para o português e organizados por grupo muscular: Peito, Costas, Ombros, Bíceps, Tríceps, Antebraço, Abdômen, Pernas, Glúteos, Panturrilhas, Pescoço, Cardio e Alongamento.

Campos de cada exercício: `id`, `nome`, `nome_en`, `grupo`, `primarios`, `secundarios`, `mapa` (músculos no mapa do app), `equipamento`, `nivel`, `categoria`, `mecanica`, `forca`, `impacto` (alto = pliometria), `imagens` (duas fotos, início e fim do movimento) e `instrucoes_en`.

As fotos vêm do CDN jsDelivr, fixadas no commit indicado em `commit`, e alternam no app como uma animação.

## Treinos

- **Plano:** A, B e C da rotina semanal, com séries e repetições que mudam conforme a fase.
- **Meus treinos:** montados no app (Treinos > Meus treinos > Montar novo treino). Escolha o grupo muscular, adicione exercícios da biblioteca, defina séries e repetições (em branco segue a fase) e a ordem. Ficam salvos na conta (`usuarios/{uid}.treinos`).
- **Gerador automático:** Treinos > Gerar programa automático. Escolha dias por semana (2 a 6), local (academia, só halteres ou em casa) e tempo por treino (30, 45 ou 60 min). O app monta a divisão (full body, superior/inferior, grupos por dia ou empurrar/puxar/pernas) só com exercícios de baixo impacto, com séries, repetições, descanso e carga sugerida (última carga registrada). Em 30 min, usa bi-sets. Pode salvar e já distribuir na semana.
- **Semana:** Treinos > Semana. Escolha o que fazer em cada dia (treino, cardio, caminhada leve ou descanso). A tela Hoje segue essa agenda (`usuarios/{uid}.agenda`).
- **Campos por exercício:** séries, repetições, descanso (com cronômetro automático ao marcar a série), carga alvo, método (bi-set com o próximo ou drop-set na última série) e observação.
- **Modelos:** seis treinos prontos de baixo impacto: Full body em máquinas; Peito, ombros e tríceps; Costas e bíceps; Pernas e glúteos sem impacto; Halteres (casa ou academia); Core e mobilidade. Dá para começar direto ou copiar e editar.

## GIFs dos exercícios

Coloque os arquivos em `gifs/` com o id do exercício (ex.: `gifs/legpress.gif`) e adicione o id na lista `GIFS_PRONTOS` no `index.html`. Ids: legpress, puxada, supmaq, remsent, flexora, prancha, sentlev, desenv, puxneutra, crucifixo, extensora, panturrilha, deadbug, supinc, remuni, abducao, roscapolia, tricpolia, farmer, bike, eliptico, esteira, hidro, caminhada.

## Ao publicar uma nova versão

Troque a versão (`meutreino-v8`) no `sw.js` (v2, v3...) para os celulares baixarem a versão nova.
