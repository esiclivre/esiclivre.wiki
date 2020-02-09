Objetivando uma melhor organização do projeto será adotado algumas convenções no que se diz respeito a estilização do código, paradigma de programação e arquitetura.


# Estilização

Para manter manter um padrão visual estamos adotado a [PSR-1](https://www.php-fig.org/psr/psr-1/) e [PSR-2](https://www.php-fig.org/psr/psr-12/) que padronizam coisas como:
- Nome de Clases, contantes e métodos;
- Charset;
- Tags PHP;
- Responsabilidades únicas por arquivo;
- Espaços no lugar de tabs;
- Tamanho do recuo;


## Paradigma de Programação.

O projeto contenha atualmente um misto de paradigmas, as novas funcionalidades irão adotar a Orientação a objetos.


## Organização de diretórios.

Atualmente não existe uma estrutura clara, mas segue abaixo o objetivo:

```
- classes
  - Controllers
  - Entities
  - Middlewares
  - Storages
  - ViewsEngine
- dependencies
- public
  - assets
    - css
    - images
    - js
- node_modules
- resources
- routers
- scripts
  - sql
- storages
  - cache
  - logs
- vendor
- views
```
