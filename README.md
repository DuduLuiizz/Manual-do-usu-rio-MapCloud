# Manual do usuário — App MapCloud

Documentação técnica e interativa de um sistema de gestão de transporte (TMS), organizada como uma aplicação web estática para treinamento e consulta de processos operacionais.

Esta é uma **edição demonstrativa de portfólio**, com dados operacionais, identificadores pessoais e documentos fiscais removidos das ilustrações. Ela documenta o aplicativo; não é uma distribuição do software nem um ambiente operacional conectado à MapCloud.

## Demonstração online

**[Acesse o manual interativo — GitHub Pages](https://duduluiizz.github.io/Manual-do-usu-rio-MapCloud/)**

Explore as 25 seções diretamente pelo navegador, sem precisar baixar ou instalar o projeto.

## Recursos

- 25 seções organizadas por módulo e perfil de usuário: Set Canhoto, Set Transporte, motorista e balcão.
- Navegação lateral responsiva, com instruções de uso, ilustrações e fluxos de operação.
- Exportação da seção selecionada em PDF.
- Acesso aos vídeos de treinamento hospedados externamente, quando disponíveis.

## Tecnologias

HTML5, CSS3 e JavaScript, com [html2canvas](https://html2canvas.hertzen.com/) e [jsPDF](https://github.com/parallax/jsPDF) para a exportação de páginas.

## Como executar

Não há backend, banco de dados nem dependências de instalação do projeto.

1. Clone este repositório.
2. Abra `index.html` em seu navegador ou, de preferência, sirva a pasta com um servidor HTTP local. Exemplo:

   ```bash
   python -m http.server 8000
   ```

3. Acesse `http://localhost:8000` e selecione uma seção no menu.

As bibliotecas de exportação em PDF estão incluídas localmente, com suas respectivas licenças, então a documentação e a geração de PDF podem ser usadas sem conexão externa quando servidas por HTTP local. Os vídeos continuam vinculados ao domínio original e dependem da disponibilidade do serviço externo.

## Estrutura

```text
index.html           Manual interativo, estilos e lógica de navegação
assets/figuras/      Ilustrações da edição anonimizada
assets/vendor/       Bibliotecas de PDF e suas licenças
```

Os nomes dos módulos e as marcas são mantidos para identificação do produto documentado. Não estão incluídos dados cadastrais reais, documentos fiscais originais, arquivos de teste, credenciais ou as capturas originais que contenham informações operacionais.
