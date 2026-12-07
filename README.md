# Demo Django + Tailwind + Docker

Projeto desenvolvido como parte das atividades da disciplina de Programação Web. A aplicação consiste em um site dinâmico simples utilizando **Django**, estilizado com **Tailwind CSS** (via CDN), dados armazenados em banco de dados **SQLite** e ambiente orquestrado com **Docker**.

---

## Autor

- **Nome:** Gustavo Zacarias Souza
- **Curso:** Ciência da Computação
- **Matrícula:** 22.1.4112
- **Disciplina:** Programação Web (BCC481)
- **Instituição:** Universidade Federal de Ouro Preto (UFOP)

---

## Tecnologias Utilizadas

- [Python 3.12](https://www.python.org/)
- [Django 5.1](https://www.djangoproject.com/)
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [SQLite](https://www.sqlite.org/)
- [Docker](https://www.docker.com/) & [Docker Compose](https://docs.docker.com/compose/)

---

## Como Executar o Projeto

1. **Clonar o repositório:**
   ```bash
   git clone https://github.com/guzsouza/demo-django.git
   cd demo-django
   ```

2. **Subir os containers Docker:**
   ```bash
   docker compose up --build
   ```

3. **Acessar a aplicação:**
   - Página Inicial: http://localhost:8000/
   - Nova Mensagem: http://localhost:8000/nova/
   - Editar / Remover Mensagem: pelos links em cada mensagem da página inicial (`/mensagens/<id>/editar/` e `/mensagens/<id>/remover/`)
   - Página Sobre: http://localhost:8000/sobre/
   - Painel Administrativo: http://localhost:8000/admin/

4. **Criar um superusuário no Django (Admin):**
   ```bash
   docker compose exec web python manage.py createsuperuser
   ```

---

## Capturas de Tela

### Roteiros 1 e 2: página inicial, página Sobre e painel admin

**Página inicial** listando as mensagens do banco, com o autor de cada uma:

![Página inicial](images/home.png)

**Página Sobre** (`/sobre/`):

![Página Sobre](images/sobre.png)

**Painel administrativo:**

![Painel administrativo](images/admin-home.png)

**Cadastro de mensagem pelo admin:**

![Adicionar mensagem no admin](images/admin-message.png)

**Lista de mensagens no admin:**

![Lista de mensagens no admin](images/admin-messages.png)

### Roteiro 3: categorias (relacionamento um-para-muitos)

**Painel admin** com o novo model Categorias:

![Admin com Categorias](images/categories.png)

**Cadastro de mensagem** com a escolha da categoria:

![Escolha da categoria no cadastro de mensagem](images/msg-categories.png)

**Página inicial** exibindo o selo da categoria na mensagem:

![Mensagem com categoria na página inicial](images/tagged-msg.png)

### Roteiro 4: tags (relacionamento muitos-para-muitos)

**Cadastro de tag** pelo admin:

![Adicionar tag no admin](images/roteiro4-pagetags.png)

**Cadastro de mensagem** com a seleção de tags em dois painéis (disponíveis / escolhidas):

![Seleção de tags no cadastro de mensagem](images/roteiro4-tagmensagespg.png)

**Página inicial** exibindo as tags de cada mensagem:

![Mensagens com tags na página inicial](images/roteiro4-msgtag.png)

### Roteiro 5: formulário público para publicar mensagens

**Formulário** em `/nova/`:

![Formulário de nova mensagem](images/roteiro5-paginanova.png)

**Validação:** tentativa de publicar com o título em branco:

![Validação de título em branco](images/roteiro5-paginanovaerro.png)

**Após publicar**, o site volta para a página inicial com o aviso de sucesso e a nova mensagem no topo da lista:

![Mensagem publicada com sucesso](images/roteiro5-imagempublicada.png)

### Roteiro 6: editar e remover mensagens (ciclo CRUD completo)

**Página inicial** com os links "editar" e "remover" em cada mensagem:

![Links de editar e remover](images/roteiro6-editremovemsg.png)

**Formulário de edição** em `/mensagens/<id>/editar/`, já preenchido com os dados atuais, inclusive as tags:

![Formulário de edição preenchido](images/roteiro6-edicao.png)

**Após salvar a edição**, o site volta para a página inicial com o aviso de sucesso e a mensagem alterada:

![Mensagem atualizada com sucesso](images/roteiro6-msgedicao.png)

**Página de confirmação** antes de remover:

![Confirmação de remoção](images/roteiro6-confirmremove.png)

**Após confirmar a remoção**, o aviso aparece e a mensagem some da lista:

![Mensagem removida](images/roteiro6-msgremoved.png)

**Página 404** ao tentar editar uma mensagem que não existe (`/mensagens/9999/editar/`):

![Página 404 para mensagem inexistente](images/roteiro6-404.png)
