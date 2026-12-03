# Loja Dois — E-commerce de Moda Feminina

Projeto pessoal de desenvolvimento frontend que simula uma plataforma de comércio eletrônico voltada ao segmento de moda feminina, com catálogo de produtos, carrinho de compras e encaminhamento de pedidos via WhatsApp.

## Demonstração

https://loja-feminina-smoky.vercel.app/

## Tecnologias utilizadas

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- shadcn/ui
- React Context API
- Lucide React
- Vercel

## Funcionalidades

- Interface responsiva.
- Catálogo de produtos.
- Filtros por categoria e ordenação.
- Páginas individuais de produtos.
- Seleção de tamanho e cor.
- Adição, remoção e atualização de itens no carrinho.
- Cálculo automático do valor total.
- Formulário de checkout.
- Encaminhamento de pedidos via WhatsApp.

## Estrutura do projeto

- `app/` — Páginas e rotas da aplicação.
- `components/` — Componentes reutilizáveis da interface.
- `components/ui/` — Componentes de interface.
- `contexts/` — Gerenciamento de estado global.
- `hooks/` — Hooks reutilizáveis.
- `lib/` — Dados dos produtos, tipagens e funções auxiliares.
- `public/` — Imagens e recursos estáticos.

## Arquitetura

A aplicação utiliza o App Router do Next.js, com componentes reutilizáveis e gerenciamento de estado do carrinho por meio da React Context API.

O catálogo utiliza dados locais definidos em TypeScript, permitindo a execução da aplicação sem dependência de uma API externa ou banco de dados.

A finalização dos pedidos ocorre por meio do WhatsApp, sem processamento de pagamentos diretamente na plataforma.

## Executando localmente

Pré-requisitos:

- Node.js 20.9 ou superior.
- npm.

Instale as dependências:

`npm ci`

Inicie o servidor de desenvolvimento:

`npm run dev`

Acesse:

http://localhost:3000

## Melhorias futuras

- Persistência dos itens do carrinho.
- Integração com API REST.
- Gerenciamento de produtos por painel administrativo.
- Integração com banco de dados.
- Implementação de testes automatizados.
- Revisão das configurações de build e tipagem.

## Autor

Thyago Oliveira

GitHub: https://github.com/ThyagoOliveira-dev
