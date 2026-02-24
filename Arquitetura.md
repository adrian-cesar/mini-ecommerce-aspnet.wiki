Arquitetura do Sistema

O sistema adota arquitetura monolítica utilizando padrão MVC (Model-View-Controller).

Camadas:

Controller → Recebe requisições HTTP

Service → Implementa regras de negócio

Repository → Acesso ao banco

Model → Entidades do domínio

View (Razor) → Interface com o usuário

Benefícios:

Organização do código

Separação de responsabilidades

Facilidade de manutenção

A camada de apresentação será desenvolvida utilizando Razor integrado ao ASP.NET Core, com estilização através do Bootstrap.