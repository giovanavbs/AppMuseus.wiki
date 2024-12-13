(as telas descritas nessa Wiki são da versão anterior do aplicativo prototipado, por isso não correspondem as reais apresentadas no video)

# TELA 1 

<img src="https://github.com/giovanavbs/flutter_cience/blob/main/img_wiki/tela1.jpeg" width="350" height="450">

## MAPA DE NAVEGAÇÃO
O botão “Museus” vai para a tela 2 mostrando a lista de museus de ciência na cidade de São Paulo com fotos clicáveis.

O botão “Pessoas” vai para a tela 4 mostrando a lista de cientistas com exposições em museus.

O botão “Favoritos” vai para a tela 5 mostrando a lista de exposições e cientistas adicionados aos favoritos.

O icone de pessoa no canto superior direito leva para a tela 6 para o usuario realizar o login.

## CARACTERISTICAS
Tela estática.

## WIDGETS
Button – os botões que vão redirecionar o usuário para as outras páginas vão ser Button com uma imagem.

## CODIGO DE IMPLEMENTAÇÃO

**BUTTON COM IMAGEM**

```
Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text('imagem no botão'),
        ),
        body: Center(
child: ElevatedButton(
  onPressed: () {
	// ação do botão aqui
  },
  child: Image.asset(
    'pasta/imagem.png',
       ),
    ),
  }
}
```

# TELA 2 

<img src="https://github.com/giovanavbs/flutter_cience/blob/main/img_wiki/tela2.jpeg" width="350" height="450">

## MAPA DE NAVEGAÇÃO
Ao clicar na foto de qualquer museu, o usuário será encaminhado para a tela 3 que mostrará as exposições disponíveis nesse museu.

## CARACTERISTICAS
Tela dinâmica.

## WIDGETS
Essa tela também terá um Button com implementação idêntica ao da tela 1 para o icon de login.

GridView - para colocar as fotos e nomes dos museus será usado uma GridList com parametros proprios.


## CODIGO DE IMPLEMENTAÇÃO
**GRID VIEW (GRIDLIST)**
```
Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text('gridlist com 3 elementos possuindo foto e texto como exemplo'),
        ),
        body: MyGridView(),
      ),
    );
  }
}

class MyGridView extends StatelessWidget {
  // Lista de dados para os elementos da grid (imagens e textos)
  final List<Map<String, dynamic>> elementos = [
    {
      'image': 'pasta/imagem.jpg',
      'text': 'nome'
    },
    {
      'image': 'pasta/imagem.jpg',
      'text': 'nome'
    },
    {
      'image': 'pasta/imagem.jpg',
      'text': 'nome'
    },
  ];

  @override
  Widget build(BuildContext context) {
    return GridView.builder(
      itemCount: items.length,
      gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 1,  // 1 elemento por linha
      ),
      itemBuilder: (context, index) {
        return Card(
          margin: EdgeInsets.all(10), // espaço entre o elemento e o texto
          child: Column(
            children: [
              Image.asset(
                items[index]['image'],
              ),
                child: Text(
                  items[index]['text'],
                  style: TextStyle(fontSize: 10), // tamanho fonte
                ),
              ),
            ],
          ),
        );
      },
    );
  }
}
```

# TELA 3 

<img src="https://github.com/giovanavbs/flutter_cience/blob/main/img_wiki/tela3.jpeg" width="350" height="450">

## MAPA DE NAVEGAÇÃO
Ao clicar na foto de qualquer pessoa, o usuário será encaminhado para a tela 6 que mostrará os feitos realizados por cada pessoa.

## CARACTERISTICAS
Tela dinâmica.

## WIDGETS
Essa tela também terá um Button com implementação idêntica ao da tela 1 para o icon de login.

Essa tela também terá uma GridView como a tela 2 mas com parametros proprios.

ImageButton - O botão no canto superior direito da foto será um botão com imagem que altera assim que o usuario pressiona.

# CODIGO DE IMPLEMENTAÇÃO

```
Widget build(BuildContext context) {
    return ImageButton(
        children: <Widget>[],
        width: 100,
        height: 50,
        pressedImage: Image.asset(
          "pasta/imagem.png",
        ),
        unpressedImage: Image.asset("pasta/imagem.png"),
    );
}
```

# TELA 4 

<img src="https://github.com/giovanavbs/flutter_cience/blob/main/img_wiki/tela4.jpeg" width="350" height="450">

## MAPA DE NAVEGAÇÃO
Ao clicar na foto de qualquer lugar, o usuário será encaminhado para a tela 7 que mostrará as pesquisas sintetizadas em cada laboratório.

## CARACTERISTICAS
Tela dinâmica.

## WIDGETS
Essa tela também terá um Button com implementação idêntica ao da tela 1 para o icon de login.

Essa tela também terá uma GridView como a tela 2 mas com parametros proprios.

Essa tela também terá um ImageButton como a tela 3 para favoritar os cientistas

# TELA 5 

<img src="https://github.com/giovanavbs/flutter_cience/blob/main/img_wiki/tela5.jpeg" width="350" height="450">

## MAPA DE NAVEGAÇÃO
Essa tela mostra as exposições e cientistas adicionados aos favoritos pela usuario.

## CARACTERISTICAS
Tela estatica.

## WIDGETS
Essa tela também terá um Button com implementação idêntica ao da tela 1 para o icon de login.

ListView - a lista de favoritos/destaques será criada por meio de uma ListView programada com parametros proprios.


## CODIGO DE IMPLEMENTAÇÃO
**LIST VIEW**
```
ListView(
  padding: const EdgeInsets.all(8),
  children: <Widget>[
    Container(
      height: 50,
      color: Colors.blue[600],
      child: const Center(child: Text('nome cientista/museu')),
    ),
    Container(
      height: 50,
      color: Colors.blue[500],
      child: const Center(child: Text('nome cientista/museu')),
    ),
    Container(
      height: 50,
      color: Colors.blue[100],
      child: const Center(child: Text('nome cientista/museu')),
    ),
  ],
)
```

# TELA 6

<img src="https://github.com/giovanavbs/flutter_cience/blob/main/img_wiki/tela6.jpeg" width="350" height="450">

## MAPA DE NAVEGAÇÃO
Essa tela não possui nenhuma interação direta, seu proposito é apenas que o usuário possa ver quais exposições estão disponíveis e ler suas descrições. Na parte inferior esquerda será adicionado um botão de “voltar” que direcionara o usuário para a tela inicial novamente.

## CARACTERISTICAS
Tela estatica.

## WIDGETS
Essa tela também terá um Button com implementação idêntica ao da tela 1 para o icon de login.

TextField - permite que o usuario digite texto, por isso vai ser utilizado nas caixas de usuario e senha.

TextButton - o botão "Login".


## CODIGO DE IMPLEMENTAÇÃO
** TELA DE LOGIN BASE**

```
  Widget build(BuildContext context) {
    return MaterialApp(
      home: LoginScreen(),
    );
  }
}

class LoginScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Login Screen'),
      ),
          body: Center(
           child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: <Widget>[
              Image.asset(
                'pasta/imagem.png', // foto usuario
                height: 120,
              ),
              SizedBox(height: 30),
              TextField(
                decoration: InputDecoration(
                  labelText: 'usuario',
                  hintText: 'digite o usuario',
                  prefixIcon: Icon(Icons.person), // pessoa de icon
                  border: OutlineInputBorder(),
                ),
              ),
              SizedBox(height: 30),
              TextField(
                obscureText: true,
                decoration: InputDecoration(
                  labelText: 'senha',
                  hintText: 'digite a senha',
                  prefixIcon: Icon(Icons.lock), // cadeado de icon
                  border: OutlineInputBorder(),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

**BUTTON**
```
Widget build(BuildContext context) {
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: <Widget>[
          TextButton(
            style: TextButton.styleFrom(
              textStyle: const TextStyle(fontSize: 20),
            ),
            onPressed: null,
            child: const Text('login'),
          ),
```