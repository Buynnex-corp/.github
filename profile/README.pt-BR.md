<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/buynnex-corp/.github/main/profile/assets/byx-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/buynnex-corp/.github/main/profile/assets/byx-logo-light.svg" alt="BYX" width="240">
  </picture>
</p>

<p align="center"><a href="https://github.com/buynnex-corp/.github/blob/main/profile/README.md">English</a> · <b>Português (Brasil)</b></p>

# Buynnex · BYX

A Buynnex desenvolve a BYX: blockchain própria e moeda nativa para o comércio, com ferramentas para acompanhar compras e vendas no comércio físico, digital, de serviços e de assinaturas.

**Estágio: pré-lançamento.** Não há rede pública nem moeda disponível. Não há listagem, data ou cotação confirmada.

[Site](https://buynnex.org/) · [Documentação](https://buynnex.org/docs/) · [Whitepaper](https://buynnex.org/whitepaper/) · [Estado do projeto](https://buynnex.org/docs/estado/)

## Objetivos

- Lançar a moeda BYX e buscar negociação em corretoras, em paralelo ao desenvolvimento dos casos de uso. Cada corretora decide de forma independente.
- Desenvolver tecnologia aberta para todo o comércio.
- Permitir que compradores recebam e consultem comprovantes gratuitamente, inclusive em compras com Pix ou cartão. O uso de BYX é opcional.
- Sustentar o projeto com serviços úteis e preços justos. Preços e taxas estão em estudo.

## Produtos

| Produto | Estágio | Finalidade |
| --- | --- | --- |
| BYX Proof | Em teste | Organizar comprovantes e mostrar quem declarou ou confirmou cada acontecimento |
| BYX Passport | Planejado | Ficha opcional de inspeções e reparos, sem expor o comprovante privado |
| BYX Connect | Planejado | Integrar sistemas de loja existentes para não registrar a venda duas vezes |

## Arquitetura

Linhas cheias existem como código. Linhas tracejadas são propostas ou software fora do repositório público.

```mermaid
flowchart LR
  apps["Aplicativos de lojas e compradores"]:::outside -.-> node["Nó byxd<br/>Módulos Cosmos SDK"]
  node --- consensus["Consenso CometBFT"]
  issuer["Emissor e verificador de comprovantes"]:::outside -.-> node
  classDef outside stroke-dasharray: 5 5
```

## Repositórios

- [**byx**](https://github.com/buynnex-corp/byx): o nó da blockchain, `byxd`, e seus módulos, sob Apache-2.0. Comece pelo [README](https://github.com/buynnex-corp/byx/blob/main/README.pt-BR.md).

## Segurança

Não relate vulnerabilidades em issues públicas. Use o [relato privado de vulnerabilidades](https://github.com/buynnex-corp/byx/security/advisories/new).
