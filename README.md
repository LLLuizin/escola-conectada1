# Escola Conectada

![Página inicial da Escola Conectada](./portfolio-preview.png)

Protótipo de uma plataforma de educação tecnológica. O projeto reúne uma página institucional, catálogo de cursos e uma área de acesso para estudantes, com autenticação preparada para integração ao Supabase.

## Partes da aplicação

- Página inicial com apresentação da proposta da escola.
- Catálogo de trilhas e planos de formação.
- Interfaces de login e cadastro.
- Área do aluno com carregamento de dados de matrícula.
- Integração com Supabase Auth e consultas ao banco de dados.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- Supabase (Auth e consultas ao banco)

## Executar localmente

1. Clone o repositório.
2. Configure a URL do projeto e a chave pública do Supabase em `config.js`.
3. Inicie um servidor local na pasta do projeto:

```bash
python -m http.server 5500
```

4. Abra [http://localhost:5500](http://localhost:5500).

A área do aluno utiliza a tabela `matriculas`. Para reproduzir o fluxo completo, configure essa tabela e as políticas de Row Level Security no Supabase. Nunca exponha uma chave `service_role` no frontend.

## Arquivos principais

- `index.html`: página institucional e catálogo.
- `style.css`: identidade visual e responsividade.
- `app.js`: interação da interface e fluxo de autenticação.
- `aluno.html` / `aluno.js`: área do estudante.
- `config.js`: configuração pública do Supabase.

## Sobre o projeto

Este projeto explora a construção de uma experiência web sem framework, conectando páginas estáticas a um serviço de autenticação e dados. Também trabalha a separação entre interface, comportamento e configuração externa.

---

Desenvolvido por [Luizin](https://github.com/LLLuizin).
