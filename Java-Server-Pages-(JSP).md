Por meio do JSP, JAVA SERVER PAGES, podemos escrever código java nas views do nosso projeto.

Para uma view ser considerada do tipo .jsp, deve ter como a primeira a linha a seguinte marcação:

<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>

Após isso podemos usar recursos java na página, seguindo os pontos abaixo:
	• O código java deve estar dentro de um ScriptLet(<% %>), sendo este um indicador para que o código entre o abre/fecha percent seja interpretado como código java.
	• Para mostar a saída de valores na tela ou métodos, usa-se a Expression tag, que é <%= %>
	• Para realizar imports, escrevemos :
	
	<% page  import="java.util.Date, java.other.libs.*"  %>
