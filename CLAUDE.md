# Regras do projeto Hall School

Leia este arquivo antes de criar ou alterar qualquer página deste repositório
(LP `index.html`, `institucional/`, `app/`, `admin/` ou qualquer página nova).
Estas regras foram pedidas pelo dono do projeto e valem para TODAS as páginas.

## 1. Primeira dobra (hero) — regra mais importante

- **No celular, tudo o que importa cabe na primeira tela, sem rolar:**
  personagens/mascote + headline + subheadline + botão (CTA).
- **No celular, o mascote/boneco é PEQUENO** (cerca de 150–190 px de altura).
  Ele nunca ocupa a primeira dobra sozinho e nunca empurra a headline ou o
  botão para baixo da tela.
- Ordem no celular: personagens/mascote no topo, logo abaixo a headline,
  a subheadline e o botão.
- No desktop, a imagem das crianças/personagens pode ocupar a largura toda,
  mas a headline e o botão continuam visíveis na primeira dobra.
- Conferir em 390×844 (iPhone 14) e 375×667 (iPhone SE): o botão principal
  precisa terminar acima do fim da tela.

## 2. Quiz e formulários no celular

- Cada pergunta do quiz cabe na primeira tela, sem rolagem.
- O mascote no quiz é pequeno, ao lado do balão de fala.
- Botão de avançar fixo no rodapé da tela.

## 3. Identidade visual

- Tipografia: **Unbounded** nos títulos e **Manrope** no texto.
- Cor principal: azul Hall (marinho `#071230` / `#0b1f52`, azul `#1d4ed8` / `#2563eb`, destaque `#7dd3fc`).
- Seções alternam azul e branco ("dobras mescladas"), nunca a página toda de uma cor só.
- Use sempre a logo (`assets/logo.png`) e o mascote Hall (`assets/app/hall-full.webp`, `assets/mascote-*.webp`).
- Não copiar arte, personagens ou marcas de terceiros (referências servem só de inspiração de estilo).

## 4. Público e mensagem

- Público: pais de crianças de 6 a 16 anos. Publicidade dirigida aos pais, nunca às crianças.
- Cursos: robótica, programação, inteligência artificial, criação de jogos,
  design gráfico, informática e empreendedorismo digital.
- Não prometer renda; falar de habilidades, portfólio e formação.

## 5. Antes de entregar qualquer página

1. Testar no celular (390×844 e 375×667) e no desktop (1366×768 e 1920×1080).
2. Conferir a regra 1 (mascote pequeno, headline e botão na primeira dobra).
3. Nenhuma rolagem lateral.
4. Formulários testados de verdade; registros de teste apagados depois.

## Infra

- Domínio: `hallscholl.v8.ia.br` (GitHub Pages, repositório `contatovrocha/hallschool-lp`).
- Banco: Supabase "V8 OSS" (`hmnhcinkmfwtutkbxejb`). Tabelas: `hallschool_leads`,
  `hallschool_contatos`, `hs_*` (app). Admin: `hallschool_admins`.
