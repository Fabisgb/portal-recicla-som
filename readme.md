# 🌱🎵 Portal Recicla Som — Instituto dos Sonhos

![ODS 12](https://img.shields.io/badge/ONU-ODS%2012%20%7C%20Meta%2012.5-15803D?style=flat-square)
![PWA Ready](https://img.shields.io/badge/PWA-Modo%20Offline%20Ativo-0284C7?style=flat-square)
![Acessibilidade](https://img.shields.io/badge/Acessibilidade-ARIA%20%26%20Focus%20Trap-0B2545?style=flat-square)

Plataforma web educativa, interativa e **sem papel**, desenvolvida especialmente para a **Escola de Música** e para a **Orquestra Recicla Som** do **Instituto dos Sonhos** (São Gonçalo – RJ), como iniciativa de **Projeto de Extensão Universitária** alinhada à **Agenda 2030 da ONU (ODS 12 — Consumo e Produção Responsáveis, Meta 12.5)**.

🔗 **Acesse o portal publicado:** [https://fabisgb.github.io/portal-recicla-som/](https://fabisgb.github.io/portal-recicla-som/)

---

## 🎯 Objetivo do Projeto

Unir **educação musical, inclusão digital e sustentabilidade** no dia a dia de alunos e professores, reduzindo drasticamente a impressão de partituras em papel durante os ensaios e incentivando o reaproveitamento criativo de materiais recicláveis na construção de instrumentos musicais.

---

## ✨ Funcionalidades Principais

### 1. 🎼 Acervo Digital de Partituras Sem Papel
- **Leitor Interativo de Pentagramas (`ABCJS`):** Renderização responsiva de partituras com cursor em tempo real, reprodução de áudio polifônico via Web Audio API, controle de andamento (`50%`, `75%` e `100%`) e **transposição automática** para instrumentos em **Dó** (Flauta, Violino, Violão), **Si♭** (Clarinete, Trompete) e **Mi♭** (Sax Alto).
- **Vitrine Organizada:** Abas rápidas por naipe (*Todas*, *Dos Professores*, *Cordas*, *Sopros*, *Percussão* e *Teoria & Coral*), paginação limpa e alternância entre visualização em **Cartões** ou **Lista Compacta** (ideal para uso no celular durante os ensaios).
- **Busca Web Integrada:** Consulta em tempo real a acervos musicais abertos (*Wikimedia Commons / IMSLP*) com leitura embutida e busca automática de gravações de referência.

### 2. 👩‍🏫 Área do Professor & 🎓 Área do Aluno
- **Área do Professor:** Painel protegido por código de acesso docente para cadastrar novas partituras em notação ABC com **pré-visualização ao vivo do pentagrama**, disponibilizando as obras imediatamente para toda a escola.
- **Área do Aluno (Caderno de Estudos):** Permite favoritar partituras, acessar o histórico de estudos recentes e acompanhar o contador individual de folhas A4 poupadas — tudo salvo localmente no dispositivo, sem necessidade de criar conta ou senha.

### 3. 🎚️ Diapasão & Afinador Digital Online
- **Seletor de Instrumentos:** Notas de referência calibradas para **Violão** (`E2 A2 D3 G3 B3 E4`), **Violino** (`G3 D4 A4 E5`), **Flauta Doce** (`C5` a `C6`) e **Ukulele** (`G4 C4 E4 A4`).
- **Nota Contínua:** Modo liga/desliga para sustentar a nota enquanto o aluno afina de ouvido.
- **Afinador Cromático por Microfone:** Detecção de frequência em tempo real (`getUserMedia` + autocorrelação) exibindo a nota tocada e o desvio exato em **cents** (acima ou abaixo da afinação ideal), acompanhado de visualizador sonoro reativo.

### 4. ♻️ Oficina Digital: Orquestra Recicla Som
- Guias ilustrados passo a passo com lista de materiais e impacto ambiental para construir instrumentos musicais a partir de resíduos recicláveis:
  - **Maracá de Garrafa PET**
  - **Tambor de Lata & Balde**
  - **Flauta de Pã (Tubos PVC)**
  - **Tubo de Chuva Ecológico**

### 5. 🌍 Calculadora Verde & Desafio Lixo Zero
- **Calculadora Verde:** Simulador interativo do impacto ambiental das turmas (folhas A4 poupadas, resíduos evitados em aterros, água economizada, árvores preservadas e embalagens reaproveitadas) com painel transparente explicando todas as premissas de cálculo.
- **Desafio Consumo Consciente:** Quiz educativo com perguntas embaralhadas, feedback explicativo imediato e emissão de um **Selo Digital Lixo Zero** personalizado e compartilhável ao final.

### 6. 🤝 Canal de Doações & Apoio Oficial
- **PIX Oficial Integrado:** QR Code real padrão Banco Central (EMV) gerado dinamicamente a partir do CNPJ oficial do Instituto (`06.113.875/0001-86`), acompanhado de botões para copiar a chave CNPJ ou o código **PIX Copia e Cola**.
- **Agendamento de Doações:** Formulário para entrega na sede ou solicitação de retirada de instrumentos usados e materiais recicláveis limpos.

---

## 🛠️ Tecnologias & Qualidade Técnica

- **Front-end:** HTML5 Semântico, CSS3, Tailwind CSS e JavaScript (ES6+).
- **Áudio & Notação Musical:** `ABCJS 6.4` e `Web Audio API` nativa (sintetizador polifônico e análise de pitch por microfone).
- **Pagamentos & Utilitários:** `qrcode-generator` (geração de QR Code PIX EMV com CRC16-CCITT).
- **PWA / Uso Offline:** Manifesto web dinâmico e `Service Worker` (`sw.js`) para garantir o funcionamento das partituras locais e do diapasão mesmo sem internet nos ensaios.
- **Acessibilidade & SEO:** Navegação por teclado, *Focus Trap* nos modais (`Esc`, `Tab` e retorno de foco), regiões `aria-live`, suporte a `prefers-reduced-motion`, metadados Open Graph e dados estruturados `Schema.org (NGO)`.

---

## 📁 Estrutura do Repositório

```text
portal-recicla-som/
├── index.html      # Aplicação web completa (interface, lógica, acessibilidade e leitor musical)
├── sw.js           # Service Worker para cache e funcionamento offline (PWA)
├── README.md       # Documentação do projeto extensionista
└── foto-capa.png   # Fotografia institucional (opcional, possui fallback automático)
```

---

## 🚀 Como Executar Localmente

1. Clone ou baixe este repositório:
   ```bash
   git clone https://github.com/fabisgb/portal-recicla-som.git
   ```
2. Abra a pasta `portal-recicla-som` no **VS Code**.
3. Utilize a extensão **Live Server** (clicando em *Go Live* no arquivo `index.html`) para visualizar o portal localmente.

---

## 👩‍💻 Autoria & Créditos Institucionais

- **Idealização e Desenvolvimento:** [Fabiana S. Guimarães](https://fabisgb.github.io/meu-portfolio/) — Graduanda em Tecnologia | Projeto de Extensão Universitária.
- **Instituição Beneficiada:** **Instituto dos Sonhos** — Organização da Sociedade Civil com 20 anos de atuação em São Gonçalo – RJ (Cultura, Meio Ambiente, Esporte, Inovação e Educação).
- *Uso de marca, identidade visual e conteúdo institucional mediante autorização do Instituto dos Sonhos para fins educacionais e extensionistas.*