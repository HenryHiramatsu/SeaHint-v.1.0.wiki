# Estruturação
## Widgets
**MainApp**
* MaterialApp: É o widget raiz que configura o tema e a navegação do aplicativo.
* Scaffold: Proporciona uma estrutura básica de layout, incluindo a barra de aplicativo (AppBar) e o corpo da página.
* SingleChildScrollView: Permite que o conteúdo do corpo da página seja rolável, o que é útil para listas longas.

**_buildCarouselSection**
* Padding: Usado para adicionar espaçamento ao redor do título da seção.
* Container: Serve como um contêiner para o carrossel, ajustando sua largura.

**_buildCarousel**
* SizedBox: Define a altura do carrossel, que é proporcional à altura da tela.
* ListView.builder: Cria uma lista rolável horizontalmente. Cada item da lista é gerado dinamicamente.

**_buildCard**
* InkWell: Um widget que detecta toques e fornece um feedback visual, permitindo a navegação para a tela da praia.
* Container: Serve como contêiner para os cards das praias, ajustando a largura e margem.
* Card: Um widget que cria um card visualmente distinto com sombra e bordas arredondadas.

# Navegação entre as páginas

A navegação entre as páginas foi feita através do widget **Navigator**. Quando o usuário toca em um card da praia:

* **Navigator.push**: Esse método é chamado para empurrar uma nova rota na pilha de navegação. Aqui, é criada uma nova instância de TelaPraia, passando os detalhes da praia selecionada como parâmetros.

* **MaterialPageRoute**: Define a nova rota e a página de destino, que é TelaPraia.
Ao voltar da TelaPraia, o usuário retorna à página anterior, que é mantida na pilha de navegação.

# Implementação das classes
Classes de Praia

As classes representam uma objetivação das praias e alguns de suas informações (atributos)

* Praia: A classe que contém atributos como **tipo**, **descricao**, **localizacao **e **curiosidade**. Atributos como **tipo ** são instâncias de outra classe (TipoPraia), que organiza as características específicas da praia.

* TipoPraia: Contém informações como nome, tipoPraia e imagem. Isso ajuda a estruturar os dados de forma organizada.

* Curiosidade: Representa curiosidades relacionadas a cada praia, que são exibidas na TelaPraia