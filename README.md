# Bancada de Conteúdo

> Uma bancada local para transformar carrosséis gerados com assistência de IA em materiais revisáveis, editáveis e exportáveis.

![Visão geral da biblioteca](media/dashboard-home.png)

Este repositório registra o processo, a experiência e as decisões de produto da **Bancada de Conteúdo**. O código-fonte, o motor de geração, os prompts operacionais e os arquivos distribuíveis são proprietários e não estão incluídos.

## O que foi construído

A Bancada de Conteúdo conecta geração e acabamento em um único fluxo local:

1. o briefing e a identidade da marca orientam a criação;
2. um template define a estrutura visual;
3. o conteúdo é gerado em Feed e, quando necessário, Stories;
4. o dashboard cataloga os projetos válidos;
5. cada slide pode ser revisado e ajustado visualmente;
6. a exportação cria a versão final sem perder o original.

## Principais capacidades

- Biblioteca com busca, grade, lista, status e últimos conteúdos editados.
- Importação por arquivo, ZIP, pasta de projeto ou código colado.
- Organização, renomeação, duplicação, exclusão e reordenação de slides.
- Editor com miniaturas, camadas, propriedades, histórico, guias e atalhos.
- Controles de texto, imagem, enquadramento, filtros, alinhamento e opacidade.
- Exportação em alta resolução com backup original único.
- Temas claro e escuro, onboarding e projeto demonstrativo seguro.
- Execução local usando o navegador já instalado no computador.

## Tecnologias utilizadas

### Frontend

- **JavaScript, HTML5 e CSS3** para interface e composição visual dos carrosséis.
- **React 19** para biblioteca, navegação, editor e atualização dos estados da interface.
- **Vite** para desenvolvimento e geração do frontend distribuível.
- **Fabric.js e Moveable** para seleção, movimentação e transformação visual dos elementos.

### Backend local

- **Node.js com módulos ESM** para servidor, API local e orquestração do fluxo.
- **Sistema de arquivos local** como fonte dos projetos, catálogos, ajustes, histórico e backups.
- **Busboy** para recebimento de arquivos e pastas importadas.
- **fflate** para leitura e geração de arquivos compactados.
- Rotas locais para importação, catálogo, edição, renderização, exportação e abertura segura da pasta de origem.

### Renderização e qualidade

- **Playwright** para renderização fiel no navegador e automação dos testes de interface.
- **Sharp** para processamento e validação de imagens.
- **Node Test Runner, Pixelmatch, Axe e Tesseract** para testes funcionais, regressão visual, acessibilidade e leitura de conteúdo renderizado.

Esta versão é local e não utiliza banco de dados remoto, autenticação de usuários ou infraestrutura em nuvem.

![Organização dos slides](media/project-slides.png)

## Documentação

- [Visão geral](docs/visao-geral.md)
- [Problema e solução](docs/problema-e-solucao.md)
- [Fluxo de criação](docs/fluxo-de-criacao.md)
- [Dashboard de edição](docs/dashboard-de-edicao.md)
- [Sistema de templates](docs/sistema-de-templates.md)
- [Arquitetura conceitual](docs/arquitetura-conceitual.md)
- [Segurança e privacidade](docs/seguranca-e-privacidade.md)
- [Evolução do projeto](docs/evolucao-do-projeto.md)

## Estado do projeto

O projeto está em fase de **piloto local**. A experiência principal já é funcional e está sendo preparada para testes controlados com usuários convidados. Esta documentação não oferece instalação, download ou acesso ao produto.

## Direitos

Documentação e identidade apresentadas somente para portfólio e registro do processo. Consulte [LICENSE.md](LICENSE.md).
