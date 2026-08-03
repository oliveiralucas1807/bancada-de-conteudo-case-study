# Arquitetura conceitual

Esta visão descreve responsabilidades, sem revelar código, caminhos internos ou detalhes de implementação.

```mermaid
flowchart TB
    subgraph Criacao[Camada de criação]
      A[Briefing estruturado]
      B[Pacote de marca]
      C[Regras de template]
    end
    subgraph Projeto[Projeto local]
      D[Feed e Stories]
      E[Manifesto e metadados]
      F[Originais e backup]
    end
    subgraph Bancada[Dashboard]
      G[Catálogo]
      H[Editor visual]
      I[Histórico]
      J[Exportação]
    end
    A --> D
    B --> D
    C --> D
    D --> E
    E --> G
    G --> H
    H --> I
    H --> J
    J --> F
```

## Separação de responsabilidades

- A camada de criação entende briefing, marca e template.
- O projeto local contém os arquivos reconhecidos pelo dashboard.
- O catálogo indexa apenas projetos válidos.
- O editor registra ajustes de forma reversível.
- A exportação gera arquivos finais e preserva o primeiro original.

## Stack técnica

### Interface

O frontend usa JavaScript, HTML5, CSS3 e React 19. O Vite organiza o desenvolvimento e a construção da interface, enquanto Fabric.js e Moveable apoiam a manipulação direta dos componentes visuais.

### Backend local

O backend roda em Node.js com módulos ESM e disponibiliza uma API limitada ao ambiente local. Ele coordena:

- descoberta e catalogação de projetos válidos;
- leitura e gravação controlada dos arquivos do projeto;
- importação de HTML, pastas e arquivos compactados;
- persistência de ajustes e histórico;
- backup original único;
- renderização e exportação;
- abertura segura da pasta de origem.

Busboy trata os uploads e fflate processa arquivos compactados. Nesta etapa, o próprio sistema de arquivos funciona como armazenamento: não há banco de dados remoto, contas de usuário ou sincronização em nuvem.

### Renderização e validação

Playwright executa o conteúdo no navegador usado como referência visual. Sharp processa imagens, e a suíte de qualidade combina o test runner do Node.js, Pixelmatch, Axe e Tesseract para cobrir comportamento, regressões visuais, acessibilidade e leitura do material renderizado.

## Limites atuais do backend

O servidor foi concebido para uso individual no computador do usuário e não deve ser exposto diretamente à internet. Uma versão online exigirá autenticação, autorização, banco de dados, armazenamento isolado, filas de renderização, limites de uso, observabilidade e uma infraestrutura de segurança própria.
