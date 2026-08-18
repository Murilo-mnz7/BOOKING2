# BOOKING2
# Booking Front-End MVP

## Objetivo

Criar um MVP funcional inspirado na interface do Booking.com, focado em pesquisa de hospedagens, exibição de resultados e detalhes de acomodações.

---

## 1. Visão Geral do Projeto

O Booking.com possui uma interface centrada em três pilares:

- Busca simples e direta (destino, datas, número de hóspedes)
- Lista de resultados com filtros (preço, avaliação, comodidades)
- Página detalhada da acomodação (fotos, descrição, avaliações, mapa)

O MVP irá replicar essas três áreas essenciais.

---

## 2. Objetivo do MVP

- Pesquisar hospedagens por cidade
- Selecionar datas e número de hóspedes
- Exibir resultados com informações básicas
- Visualizar detalhes de uma hospedagem
- Navegação simples e responsiva

---

## 3. Funcionalidades do MVP

### 3.1 Página Inicial (Home)

- Barra de navegação superior
- Banner de busca contendo:
  - Campo de destino
  - Datas (check-in / check-out)
  - Número de hóspedes
  - Botão Buscar

### 3.2 Página de Resultados

Cada card deve conter:

- Foto principal
- Nome da acomodação
- Localização
- Nota de avaliação
- Preço por noite
- Botão Ver detalhes

### 3.3 Página de Detalhes

- Galeria de imagens
- Nome e localização
- Descrição
- Comodidades
- Avaliações
- Mapa estático
- Botão Reservar (não funcional)

### 3.4 Responsividade

- Mobile-first
- Layout fluido
- Componentes adaptáveis

---

## 4. Arquitetura do Projeto

### 4.1 Tecnologias

- HTML5
- CSS3 / Tailwind / Bootstrap
- JavaScript (ES6+)
- Framework opcional: React ou Vue
- API: Mock JSON local ou JSON Server

### 4.2 Estrutura de Pastas

```bash
/booking-mvp
│── /src
│   ├── /components
│   ├── /pages
│   ├── /assets
│   ├── /styles
│   ├── /services
│── index.html
│── app.js
│── styles.css
│── mock-data.json
```

---

## 5. Passo a Passo de Desenvolvimento

### PASSO 1 — Criar o layout base

- Header fixo com logo e navegação
- Container central para o formulário de busca
- Estilização inspirada no Booking (azul, branco, cantos arredondados)

### PASSO 2 — Implementar o formulário de busca

Campos obrigatórios:

- Destino
- Datas
- Hóspedes
- Botão Buscar

A busca deve redirecionar para `/resultados`.

### PASSO 3 — Criar o mock de dados

Arquivo `mock-data.json`:

```json
[
  {
    "id": 1,
    "nome": "Hotel Central",
    "cidade": "São Paulo",
    "preco": 250,
    "nota": 8.7,
    "imagem": "hotel1.jpg",
    "descricao": "Ótima localização e conforto.",
    "comodidades": ["Wi-Fi", "Piscina", "Academia"]
  }
]
```

### PASSO 4 — Página de resultados

- Filtrar dados pelo destino informado
- Renderizar cards
- Criar navegação para `/detalhes/:id`

### PASSO 5 — Página de detalhes

- Carregar dados pelo ID
- Exibir galeria, descrição, comodidades e avaliações
- Botão Reservar (não funcional)

### PASSO 6 — Responsividade

- Ajustar grid
- Ajustar galeria
- Ajustar formulário de busca

### PASSO 7 — Testes básicos

- Testar fluxo completo
- Testar mobile
- Testar filtros simples

---

## 6. Referência Visual (Interface do Booking)

### Elementos marcantes

- Azul principal: #003580
- Botões arredondados
- Cards com sombra leve
- Fotos grandes
- Layout limpo

### Componentes a replicar

- Barra de busca centralizada
- Cards com foto + informações
- Página de detalhes com galeria horizontal
- Tipografia simples

---

## 7. Roadmap Pós-MVP

- Sistema real de reservas
- Login e autenticação
- Filtros avançados
- Integração com API real
- Mapa interativo
- Avaliações de usuários
- Favoritos

---

## 8. Conclusão

Documentação completa, organizada e pronta para uso no VS Code.

Se quiser, posso gerar também:

- Wireframes
- Design System
- Código inicial em React/Vue
- Mock com várias hospedagens
