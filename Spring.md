**Como eu digo ao Spring framework que dependências de uma classe gerenciar?**

Fazendo com que uma classe se torne um componente gerenciável, com a annotation @Bean, @Component, ou suas ramificações como @Service, @Entity etc.

Para dizer que um atributo de uma classe é uma dependência da mesma, além de inserir uma anotação @Component na classe, é necessário em seus atributos inserir a anotação @Autowired, de modo que o Spring fique responsável por gerenciar as dependências dessa classe, assim o Spring irá percorrer a aplicação e encontrar classes que deem match com a dependência necessária, ou seja, que herdam da classe base deste objeto.

O Core do Spring Framework é a injeção de dependências, e o mesmo faz isso ao entender as annotations utilizadas nas classes e gerenciando suas possíveis dependências, como em um instancia mento automático.

Na execução da aplicação o Spring procura por possiveis classes que são candidatas a componentes gerenciaveis, geralmente estão com a annotation @Component, ou alguma annotation Spring derivada de component.

**Terminologias:**

**-Beans:** São as instancias que o Spring gerencia.

**-Autowired:** Se trata do processo em que o Spring identifica as dependências e identifica as correspondências para essas dependências e as preenche.

**-Injeção de dependencias:** Quando injetamos um atributo em um component, estamos injetando uma dependencia na classe.

-Inversão de controle: É basicamente em vez de deixar o controle de gerenciamento da propria classe, com ela mesma, fazemos com que o Container Spring gerencie as dependencias da classe.

**-IOC Container:** Representa qualquer processo que implementa a inversão de controle, no contexto da aplicação Spring, trata-se do contexto da aplicação.

**-Application Context:** É aonde todos os beans são criados e gerenciados, a parte mais importante do SpringFramework, onde todo o Core do framework acontece.


**Uso do @Primary**

Se tenho dois componentes que implementam uma mesma interface, como o spring irá saber qual componente desejo utilizar e realizar a injeção automática de dependências?

Se existe um preferencia sobre qual componente de uma interface se quer instanciar, pode-se utilizar a annotation @Primary antes da classe, para que  o Spring entenda e de prioridade a tal classe para ser instanciada.

Se a injeção de dependências for implementada corretamente, é um fator de grande facilidade na utilização de testes unitários.

**Bean Scope**

Dado o seguinte codigo:

Person p1 = applicationContext.getBean(Person.class);
Person p2 = applicationContext.getBean(Person.class);

Singleton: Default ao utilizae o applicationContext, Uma instancia por Spring Context, sendo as duas acima se referir em memória a mesma instancia.
Prototype: Novo bean sempre que refeita a request.
Se eu quiser instanciar multiplas instancias de determinado bean, utilizo a annotation @Scope("prototype") antes da declaração da classe, porém esta não é uma boa prática.
Uma melhor pratica seria @Scope (ConfigurableBeanFactory.SCOPE_PROTOTYPE).
De forma funcional, p1 e p2 seriam instancias diferentes, com endereços de memórias diferentes.


