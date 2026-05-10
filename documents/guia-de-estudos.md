# Guia de Estudo: Web Services RESTful e Spring Boot

Este guia sintetiza os conceitos fundamentais para a criação de serviços web RESTful utilizando o ecossistema **Spring**, abrangendo desde a inicialização do projeto até a arquitetura profunda do Spring Boot.

---

## 📝 Questionário de Revisão

As perguntas a seguir visam testar a compreensão sobre a estrutura, configuração e execução de aplicações Spring.

### Perguntas

1. Qual é a função do **Spring Initializr** no fluxo de desenvolvimento?
2. Explique o papel da anotação `@RestController`.
3. Quais são as três anotações fundamentais combinadas pela `@SpringBootApplication`?
4. Como o Spring gerencia a conversão de objetos Java em representações **JSON**?
5. Qual a diferença semântica entre `@Component`, `@Service` e `@Repository`?
6. Para que serve a anotação `@RequestParam`?
7. Como a `@Repository` beneficia a camada de dados em termos de tratamento de erros?
8. Quais as vantagens de empacotar a aplicação como um **JAR executável**?
9. O que define a abordagem **"opinativa"** (opinionated) do Spring Boot?
10. Como funciona o processo de **Component Scanning**?

---

## ✅ Chave de Respostas

> [!TIP]
> Use estas respostas para conferir seu progresso após tentar responder o questionário acima.

* **Spring Initializr:** Ferramenta de inicialização (start.spring.io) que automatiza a configuração inicial (build system, linguagem e dependências), entregando um projeto pronto para o código.
* **@RestController:** Combina `@Controller` e `@ResponseBody`. Indica que a classe lida com requisições HTTP e que o retorno dos métodos deve ser escrito diretamente no corpo da resposta (geralmente JSON).
* **@SpringBootApplication:** Integra `@Configuration` (registro de beans), `@EnableAutoConfiguration` (configuração automática baseada no classpath) e `@ComponentScan` (busca por componentes no pacote).
* **Conversão para JSON:** O Spring utiliza a biblioteca **Jackson** por padrão. Se ela estiver no classpath, o `JacksonJsonHttpMessageConverter` faz o marshalling automático dos objetos Java.
* **Diferenças de Estereótipos:**
* `@Component`: Estereótipo genérico.
* `@Service`: Indica lógica de negócio.
* `@Repository`: Indica camada de persistência e habilita tradução de exceções.


* **@RequestParam:** Vincula parâmetros da *query string* (ex: `/api?nome=Felipe`) a variáveis do método no controlador.
* **Tratamento de Erros:** O `@Repository` traduz exceções específicas (como as do Hibernate) para a hierarquia `DataAccessException` do Spring, padronizando o erro.
* **JAR Executável:** Contém todas as dependências e o servidor (Tomcat) embutido, permitindo rodar a aplicação em qualquer lugar com apenas `java -jar`.
* **Abordagem Opinativa:** O Spring Boot "toma decisões" por você, fornecendo configurações padrão razoáveis para reduzir o esforço inicial, mas permitindo customização total.
* **Component Scanning:** Processo de varredura de pacotes para registrar classes anotadas como beans. É configurado via `@ComponentScan` definindo os `basePackages`.

---