# 📄 Professional Resume Generator

Um gerador de currículos web moderno, interativo e 100% *client-side*, desenvolvido com HTML, Tailwind CSS e JavaScript puro. Permite preencher seus dados profissionais, alternar entre múltiplos estilos de layout com pré-visualização em tempo real (no formato A4) e exportar o resultado diretamente para PDF.

---

## ✨ Funcionalidades

- **Pré-visualização em Tempo Real (Live Preview):** Todas as alterações feitas no formulário refletem instantaneamente na visualização do currículo em proporções reais de folha A4 (`210mm x 277mm`).
- **5 Estilos de Layout Exclusivos:**
  1. **Classic Blue:** Layout tradicional com foto circular, cabeçalho destacado e divisão em duas colunas.
  2. **Modern Minimalist:** Design limpo, tipografia elegante, centralizado e sem foto.
  3. **Sidebar Elegant:** Modelo moderno com barra lateral escura para informações de contato, foto, habilidades e idiomas.
  4. **Executive Charcoal:** Visual corporativo com bloco superior escuro de alto contraste e organização objetiva.
  5. **Creative Emerald:** Estilo moderno com cartões arredondados e acentos visuais em verde esmeralda.
- **Seções Dinâmicas:** Adicione ou remova quantas experiências profissionais e formações acadêmicas desejar.
- **Upload de Foto de Perfil:** Suporte a upload de imagem local via `FileReader` (exibida automaticamente nos templates que suportam foto).
- **Exportação para PDF:** Geração e download instantâneo do currículo em formato PDF diretamente pelo navegador, sem necessidade de servidor back-end.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** — Estrutura semântica da aplicação.
- **Tailwind CSS (via CDN)** — Estilização rápida e responsiva da interface do formulário e layout principal.
- **JavaScript (Vanilla JS)** — Manipulação do DOM, motor dinâmico de troca de layouts e leitura de arquivos locais.
- **[html2pdf.js](https://ekoopmans.github.io/html2pdf.js/)** — Biblioteca *client-side* para conversão do template HTML em arquivo PDF.
- **Google Fonts (`Inter`)** — Tipografia moderna para a interface do usuário.

---

## 🚀 Como Executar o Projeto

Como o projeto não possui dependências de build ou back-end (todas as bibliotecas são carregadas via CDN), executá-lo é muito simples:

1. **Clone o repositório** (ou baixe o arquivo HTML):
   ```bash
   git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
