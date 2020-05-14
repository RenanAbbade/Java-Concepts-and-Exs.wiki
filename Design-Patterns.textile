Adapter:

Adapter(Adaptador)
class ClasseExistente {
public void exibir() {
        System.out.println("Metodo exibir()");
    }
}
interface InterfaceCliente {
public void mostrar();
}
class Adaptador extends ClasseExistente implements InterfaceCliente {
public void mostrar() {
        exibir();
    }
}
public class Cliente
    {
public static void Main(string[] args)
        {
            InterfaceCliente existente = new Adaptador();
            existente.mostrar();
        }
    }

De <https://pt.wikipedia.org/wiki/Adapter> 