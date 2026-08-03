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

