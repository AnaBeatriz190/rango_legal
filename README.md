# 🍔 Rango Legal – Sistema de Delivery e Apoio ao Comércio Local

> **Status do Projeto:** ⚠️ Funcional / Em Desenvolvimento (Projeto Acadêmico)

## 📋 Descrição do Projeto
O **Rango Legal** é uma plataforma web desenvolvida para atuar como um agregador de cardápios digitais e facilitador de pedidos para pequenos comerciantes, lanchonetes e marmitarias de bairro. O sistema visa fortalecer a economia local, permitindo que os clientes façam pedidos de forma extremamente ágil através de um fluxo de checkout em 3 cliques, integrando os dados diretamente ao banco de dados e gerando uma formatação automatizada para o WhatsApp do restaurante parceiro.

---

## 🎓 Contexto Acadêmico:
Este projeto está sendo desenvolvido como parte do MPV da disciplina de Empreendedorismo, no curso de Tecnologia em Sistemas para Internet, no Instituto Federal de Educação, Ciência e Tecnologia da Paraíba, Campus Picuí.

---

## 🚀 Funcionalidades Implementadas

### 👤 Área do Cliente (Público e Mobile-First)
* **🔍 Filtros e Busca Inteligente:** Barra de pesquisa em tempo real combinada com um carrossel de categorias rápidas (Pizzas, Hambúrgueres, Marmitas e Doces).
* **📍 Seletor de Localidade Dinâmico:** Filtro rápido por bairros de atuação regional (Ex: Picuí - Centro, Monte Santo, Bairro Limeira) para delimitação do raio de entrega.
* **⚙️ Modales de Customização:** Janelas flutuantes interativas ao clicar em um prato para escolha de opcionais obrigatórios (ponto da carne, tamanho da marmita) e adicionais com cálculo reativo de preço.
* **🛒 Carrinho Flutuante Persistente:** Monitoramento contínuo da quantidade de itens e do subtotal no rodapé da página.

### 💳 Checkout Limpo (Fechamento em 3 Cliques)
* **💾 Preenchimento Automatizado:** Os dados de entrega (Nome, Telefone, Endereço e Referência) são guardados no navegador do cliente para compras futuras.
* **🤝 Meios de Pagamento Reativos:** Chave Pix "Copia e Cola" dinâmica gerada na hora ou opções para pagamento na entrega (com campo inteligente e condicional para troco em dinheiro).

### ⚙️ O Fluxo de Integração (O "Pulo do Gato" do MVP)
* **📊 Banco de Dados Nuvem:** O pedido é registrado de forma estruturada no Firebase Firestore para métricas e controle da plataforma.
* **💬 Disparo Formatado:** O sistema estrutura as informações em um template padronizado e limpo, pronto para ser enviado via WhatsApp do restaurante ou integrado com APIs de automação de mensagens (Evolution API / Z-API).

---

## 🛠️ Tecnologias Utilizadas

Para garantir que a aplicação fosse extremamente leve, veloz e sem necessidade de servidores complexos de hospedagem para o MVP, adotamos uma arquitetura de arquivo único (**SPA - Single Page Application**):

* **Estrutura:** HTML5 Semântico para SEO e acessibilidade.
* **Estilização & Responsividade:** [Tailwind CSS](https://tailwindcss.com/) para construção de interfaces modernas com Grid, Flexbox e animações fluidas (`animate-fadeIn`, `animate-slideUp`).
* **Lógica do Frontend:** JavaScript Vanilla (ES6+) assíncrono para controle de rotas virtuais da SPA, manipulação do DOM e gerenciamento do estado global.
* **Banco de Dados & Nuvem:** [Firebase Firestore](https://firebase.google.com/) (v11+) integrado via módulos ESM para persistência em tempo real dos pedidos.
* **Persistência Local:** Web Storage API (`localStorage`) para salvar as informações de endereço do cliente no navegador.
* **Ícones Premium:** [Lucide Icons](https://lucide.dev/) para uma interface visual limpa e intuitiva.

---