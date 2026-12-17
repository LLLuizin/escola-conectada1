<div align="center">

# Escola Conectada

**Um protótipo de plataforma educacional com cursos, planos e área do aluno.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=222)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)

</div>

![Página inicial da Escola Conectada](./portfolio-preview.png)

## Sobre o projeto

A **Escola Conectada** é um protótipo de plataforma de educação tecnológica. A aplicação apresenta uma escola fictícia, suas trilhas de aprendizagem e uma área de acesso para estudantes.

O projeto foi pensado para reunir, em uma mesma interface, a apresentação dos cursos, os planos disponíveis e o acesso do aluno. A parte de autenticação e os dados das matrículas foram preparados para integração com o Supabase.

## O que a aplicação apresenta

- **Página inicial:** apresenta a proposta da escola e os caminhos para conhecer os cursos.
- **Catálogo de cursos:** mostra trilhas de Desenvolvimento Web, Inteligência Artificial, Cibersegurança, Análise de Dados, Robótica e UI/UX Design.
- **Planos:** apresenta opções de formação com diferentes conjuntos de benefícios.
- **Cadastro e login:** telas para criar uma conta ou entrar na plataforma.
- **Área do aluno:** página separada para visualizar os cursos vinculados à conta.
- **Resumo da matrícula:** a área do aluno apresenta indicadores de quantidade de cursos e progresso médio.
- **Integração com Supabase:** autenticação e consultas para carregar os dados do estudante.

## Algumas telas do projeto

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Catálogo e apresentação dos cursos</strong><br>
      <img src="./preview-cursos.png" alt="Página da Escola Conectada com catálogo de cursos" width="100%">
    </td>
    <td width="50%" valign="top">
      <strong>Tela de acesso</strong><br>
      <img src="./preview-login.png" alt="Modal de login da Escola Conectada" width="100%">
    </td>
  </tr>
</table>

## Tecnologias utilizadas

- **HTML5:** estrutura das páginas.
- **CSS3:** identidade visual, componentes e adaptação para telas diferentes.
- **JavaScript:** interações, abertura dos formulários e comunicação com o banco.
- **Supabase Auth:** cadastro e autenticação dos usuários.
- **Supabase Database:** consultas aos dados usados na área do aluno.

## Como executar no computador

### Requisitos

- Python instalado.
- Um projeto Supabase configurado para testar os recursos de autenticação e matrícula.

### 1. Baixe o projeto

~~~bash
git clone https://github.com/LLLuizin/escola-conectada1.git
cd escola-conectada1
~~~

### 2. Configure o Supabase

- Abra o arquivo **config.js**.
- Informe a URL do projeto Supabase e a chave pública apropriada.
- Confira o arquivo **supabase.sql** e configure a tabela **matriculas** e as políticas de Row Level Security (RLS).

A chave **service_role** não deve ser usada no código do navegador. Use somente uma chave pública e mantenha as regras de acesso configuradas no Supabase.

### 3. Inicie o servidor local

~~~bash
python -m http.server 5500
~~~

Abra [http://localhost:5500](http://localhost:5500).

## Organização do projeto

- **index.html:** página inicial, catálogo de cursos, planos e formulário de autenticação.
- **aluno.html:** área do estudante.
- **style.css:** estilos compartilhados.
- **app.js:** interações da página inicial e autenticação.
- **aluno.js:** carregamento das informações da área do aluno.
- **config.js:** dados públicos para conexão com o Supabase.
- **supabase.sql:** estrutura e instruções do banco de dados.

## Observação

Este repositório apresenta um protótipo de interface e integração. Os planos e valores exibidos fazem parte da demonstração visual; o projeto não deve ser entendido como uma plataforma comercial com cobrança já implementada.

---

**Desenvolvido por Luiz Felippe Fuly Netto da Silva.**

Contato: [lfelippenetto@gmail.com](mailto:lfelippenetto@gmail.com) · [GitHub](https://github.com/LLLuizin)
