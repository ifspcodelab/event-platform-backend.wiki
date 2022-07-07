Esta página especifica diretrizes práticas para definição de logs no projeto.

## Introdução
Logs provém visibilidade para o eventos e comportamentos de uma aplicação em execução.

## Framework de Logging
O projeto adota o framework [Logback](https://logback.qos.ch) presente no `spring-boot-starter-web`. Adotamos um framework pois possibilita de configuração, logs levels, diferentes destinosm entre outros benefícios. 

## Logging Levels

### Fatal

### Error

### Warning

### Info

### Debug

### Trace

## Level Padrão no Spring Boot
O log padrão definido em uma aplicação spring é o Info. Para mudar o level podemos alterar o arquivo `application.yml`

```yml
logging:
  level:
    root: TRACE
```

Essa configuração acaba trazendo os eventos de log de todas as dependências do projeto. Podemos alterar a configuração apenas para o pacote da aplicação, mantendo as dependencias do projeto como Info.
```yml
logging:
  level:
    root: INFO
    br:
      edu:
        ifsp:
          spo:
            ifspcodelab: ${APP_LOGGING_LEVEL:TRACE}
```
## Exemplo de código para criação do log
Como estamos usando o Lombok no projeto, não é necessário criar manualmente o log:
```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class MyClass {
    private static final Logger log = LogFactory.getLogger( MyClass.class );
    private void myMethod() {
	log.info( "This is a info message");
    }
}
```

Use a anotação `@Slf4j` na classe:

```java
import lombok.extern.slf4j.Slf4j;

@Slf4j
public class MyClass {
    private void myMethod() {
	log.info( "This is a info message");
    }
}
```

