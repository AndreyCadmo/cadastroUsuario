# Cadastro de Usuários

Um projeto Java simples que implementa um sistema de cadastro de usuário sem uso de banco de dados. Ao clicar em um botão, abre-se uma nova janela exibindo as informações do usuário.

##  Conteúdo

- `src/main/java/com/andreycadmo/cadastrousuario/...`: código-fonte Java principal.
- `.gitignore`: arquivos e pastas excluídas do controle de versão.
- `pom.xml`: arquivo de configuração Maven.

##  Funcionalidades

- Tela principal para cadastro de usuário (nome, idade e profissão).
- Ao clicar no botão de cadastro, abre uma nova janela com os dados inseridos.
- Não utiliza banco de dados; todos os dados são tratados em memória.

##  Pré-requisitos

- Java Development Kit (JDK) versão 8 ou superior.
- Apache Maven (para build e execução do projeto).

##  Como rodar

1. Clone o repositório:
```bash
git clone https://github.com/AndreyCadmo/cadastroUsuario.git
```
2. Vá para a pasta do projeto:
```
cd cadastroUsuario 
```
3. Compile:
```
mvn compile
```
4. Execute:
```
Copiar código
mvn exec:java -Dexec.mainClass="com.andreycadmo.cadastrousuario.Main"
(Substitua "Main" pela classe principal correta, se for diferente.)
```

Estrutura do projeto

```bash
cadastroUsuario/  
    ├── src/
    │   └── main/
    │       └── java/
    │           └── com/
    │               └── andreycadmo/
    │                   └── cadastrousuario/
    │                       └── Main.java
    ├── .gitignore
    └── pom.xml
```
Contribuições
Pull requests são bem-vindos! Para grandes mudanças, abra primeiro uma issue para discussão.

Licença
Este projeto está licenciado sob a MIT License — ou outra, conforme aplicável.

---

