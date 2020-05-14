Algum dia, você pode querer trocar essa implementação atual por uma que é mais rápida em determinados pontos, que use menos memória, etc. Fazendo essa mudança de implementação você não precisará alterar seu software, já que o Java EE é uma especificação muito bem determinada. O que muda é a implementação da especificação: você tem essa liberdade, não está preso a um código e a especificação garante que sua aplicação funcionará com a implementação de outro fabricante.

De <https://www.caelum.com.br/apostila-java-web/o-que-e-java-ee/#como-o-java-ee-pode-te-ajudar-a-enfrentar-problemas> 

As APIs a seguir são as principais dentre as disponibilizadas pelo Java Enterprise:

• JavaServer Pages (JSP), Java Servlets, Java Server Faces (JSF) (trabalhar para a Web, onde é focado este curso)

• Enterprise Javabeans Components (EJB) e Java Persistence API (JPA). (objetos distribuídos, clusters, acesso remoto a objetos etc)

• Java API for XML Web Services (JAX-WS), Java API for XML Binding (JAX-B) (trabalhar com arquivos xml e webservices)

• Java Autenthication and Authorization Service (JAAS) (API padrão do Java para segurança)

• Java Transaction API (JTA) (controle de transação no contêiner)

• Java Message Service (JMS) (troca de mensagens assíncronas)

• Java Naming and Directory Interface (JNDI) (espaço de nomes e objetos)

• Java Management Extensions (JMX) (administração da sua aplicação e estatísticas sobre a mesma)

De <https://www.caelum.com.br/apostila-java-web/o-que-e-java-ee/#algumas-especificaes-do-java-ee> 

O Java EE é apenas um grande PDF, uma especificação, detalhando quais especificações fazem parte deste. Para usarmos o software, é necessário fazer o download de uma implementação dessas especificações.

Existem diversas dessas implementações. Já que esse software tem papel de servir sua aplicação para auxiliá-la com serviços de infraestrutura, esse software ganha o nome de servidor de aplicação. A própria Sun/Oracle desenvolve uma dessas implementações, o Glassfish que é open source e gratuito, porém não é o líder de mercado apesar de ganhar força nos últimos tempos.

Existem diversos servidores de aplicação famosos compatíveis com a especificação do J2EE 1.4, Java EE 5 e alguns já do Java EE 6. O JBoss é um dos líderes do mercado e tem a vantagem de ser gratuito e open source. Alguns softwares implementam apenas uma parte dessas especificações do Java EE, como o Apache Tomcat, que só implementa JSP e Servlets (como dissemos, duas das principais especificações), portanto não é totalmente correto chamá-lo de servidor de aplicação. A partir do Java EE 6, existe o termo "application server web profile", para poder se referenciar a servidores que não oferecem tudo, mas um grupo menor de especificações, consideradas essenciais para o desenvolvimento web.

De <https://www.caelum.com.br/apostila-java-web/o-que-e-java-ee/#servidor-de-aplicao> 

Estrutura de um projeto java EE


	• Na pasta WEB content são localizados os arquivos HTML/JSP, arquivos estaticos.
	• Na pasta WEB-INF dentro de Web Content contém configurações e recursos necessários para nosso projeto rodar no servidor.
	• O arquivo web.xml é onde fica armazenado as configurações relativas a aplicação, junto da lista de arquivos acessados que vão ser procurados por padrão.
	• Na pasta lib, ficam todas as bibliotecas externas, como por exemplo o driver do MySql, só aceita arquivos .jar e .zip com classes dentro.
	• A pasta WEB-INF é invisivel para o usuário final.
Resumo final das pastas
• src - código fonte Java (.java)
• build - onde o Eclipse compila as classes (.class)
• WebContent - content directory (páginas, imagens, css etc vão aqui)
• WebContent/WEB-INF/ - pasta oculta com configurações e recursos do projeto
• WebContent/WEB-INF/lib/ - bibliotecas .jar
• WebContent/WEB-INF/classes/ - arquivos compilados são copiados para cá

De <https://www.caelum.com.br/apostila-java-web/novo-projeto-web-usando-eclipse/#anlise-do-resultado-final> 

O Java EE possui várias especificações, entre elas, algumas específicas para lidar com o desenvolvimento de uma aplicação Web:
• Servlet
• JSP
• JSTL
• JSF

Um Servlet Container é um servidor que suporta essas funcionalidades, mas não necessariamente o Java EE Web Profile nem o Java EE completo. É indicado a quem não precisa de tudo do Java EE e está interessado apenas na parte web (boa parte das aplicações de médio porte encaixam-se nessa categoria).
Há alguns servlet containers famosos no mercado. O mais famoso é o Apache Tomcat, mas há outros como o Jetty, que nós da Caelum usamos muito em projetos e o Google usa em seu cloud Google App Engine.

De <https://www.caelum.com.br/apostila-java-web/o-que-e-java-ee/#servlet-container> 
