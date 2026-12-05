# Zoo Kids 🦁

Aplicativo de zoológico para crianças, feito em **React Native** com **Expo**. A criança faz o cadastro, entra no app e explora os territórios do zoológico. Em cada território, ela toca num animal para ver a ficha dele, com habitat, expectativa de vida e alimentação.

> 📌 A versão mais completa do app está na branch [`flatlist`](../../tree/flatlist). A branch `main` também guarda o back-end em PHP e o script do banco de dados.

![Capa](./docs/capa.jpg)

## 📱 Telas

| Tela | O que tem |
|------|-----------|
| **Abertura** | Ilustração do zoológico com um ícone girando, por 2 segundos |
| **Cadastro** | Nome, idade, e-mail e senha, com animação de entrada |
| **Login** | Nome e senha, além dos botões de entrar com Google e com telefone (só visuais) |
| **Home** | Lista com 6 territórios coloridos |
| **Território 1** | Onça-pintada, onça-parda, jacaré, elefante e lobo-guará |
| **Ficha do animal** | Foto, habitat, expectativa de vida e alimentação, numa janela |
| **Perfil** | Dados do usuário, edição numa janela e botão para deletar o perfil |

<p>
  <img src="./docs/1-abertura.jpg" width="200">
  <img src="./docs/2-cadastro.jpg" width="200">
  <img src="./docs/3-login.jpg" width="200">
  <img src="./docs/4-territorios.jpg" width="200">
</p>
<p>
  <img src="./docs/5-animais.jpg" width="200">
  <img src="./docs/6-ficha-animal.jpg" width="200">
  <img src="./docs/7-perfil.jpg" width="200">
  <img src="./docs/8-editar-perfil.jpg" width="200">
</p>

## 🧭 Como funciona

![Como o app funciona](./docs/como-funciona.jpg)

## 🛠️ Tecnologias

**App**
- React Native 0.73 e Expo SDK 50
- React Navigation (Native Stack)
- AsyncStorage
- Axios
- react-native-animatable
- react-native-vector-icons (FontAwesome5 e AntDesign)
- Fonte Changa One (@expo-google-fonts/changa-one)

**Back-end**
- PHP com PDO (classes `Model` e `Dao`)
- MySQL / MariaDB (banco `bdzookids`)

## ▶️ Como rodar

    git checkout flatlist
    npm install
    npx expo start

Abra no app **Expo Go** pelo QR Code.

Para o cadastro também gravar no banco:

1. Instale o [XAMPP](https://www.apachefriends.org/) e importe `src/banco-de-dados/bdzookids.sql` (branch `main`) no phpMyAdmin.
2. Deixe a API acessível em `http://localhost/bdzookids/`, o endereço usado pelo app.

## 💬 Sobre o projeto

O Zoo Kids é um app de zoológico pensado para crianças, que fiz junto com colegas em React Native. A ideia era que a criança pudesse "passear" pelo zoológico pelo celular e aprender um pouco sobre cada animal.

Quando o app abre, aparece uma ilustração do zoológico cheia de bichos, e logo depois vem o cadastro, onde a criança coloca nome, idade, e-mail e senha. Depois do login, ela chega na tela dos territórios, que são cartões coloridos, cada um com um tema. No primeiro território estão a onça-pintada, a onça-parda, o jacaré, o elefante e o lobo-guará. Tocando em qualquer um deles, abre uma janelinha com a foto e as informações: onde ele vive, quanto tempo vive e o que come.

Também tem a tela de perfil, que mostra os dados da criança e permite editar tudo ou apagar o perfil. Caprichamos bastante no visual, com fundos de selva, botões em formato de placa de madeira, uma fonte mais divertida e animações nas entradas das telas, porque o público é infantil e o app precisava ser chamativo.

Foi um projeto em que aprendi a navegar entre várias telas, a guardar dados no próprio celular e a mandar informações do app para um back-end em PHP.

### Tecnologias que usei

- **React Native:** o framework do app. Cada tela fica numa pasta dentro de `src/pages`, e as partes que se repetem (cabeçalho com botão de voltar, barra de navegação inferior e tela de carregamento) ficam em `src/components`.

- **Expo (SDK 50):** usei para criar e rodar o projeto e testar no celular pelo Expo Go.

- **React Navigation:** todas as telas ficam num Native Stack Navigator, sem o cabeçalho padrão. A navegação entre elas é feita com `navigation.navigate()`, e os componentes de cabeçalho e barra inferior usam o `useNavigation`.

- **FlatList:** os territórios da Home e os animais de cada território são listas de objetos exibidas com `FlatList`. Cada item é um `Pressable` com uma imagem de fundo e o nome por cima.

- **Modal:** a ficha do animal abre num `Modal`, que mostra o animal guardado no estado `selectedAnimal`. O perfil também usa um `Modal` para o formulário de edição.

- **AsyncStorage:** depois do cadastro, o nome, a idade, o e-mail e a senha ficam salvos no aparelho. O login compara o que a pessoa digitou com o que foi salvo, e o perfil lê esses dados para mostrar na tela.

- **Axios:** o cadastro envia os dados do usuário por `POST` para o back-end em PHP.

- **PHP e MySQL:** na branch `main` ficam as classes `User` e `Animal`, os DAOs (`UserDao` e `AnimalDao`) com consultas preparadas pelo PDO e o script `bdzookids.sql`, com as tabelas `tbuser` e `tbanimal`.

- **react-native-animatable:** dá as animações de entrada, como `fadeInDown`, `fadeInUp`, `fadeInLeft` e `flipInX`. Na tela de abertura, usei o `Animated` do próprio React Native para fazer o ícone girar.

- **Ícones e fonte:** os ícones dos campos vêm do `react-native-vector-icons` (FontAwesome5 e AntDesign), e a fonte Changa One, do `@expo-google-fonts`, deixa o texto com cara de desenho.

- **Alert e ActivityIndicator:** o `Alert` avisa quando falta preencher algum campo ou quando o login está errado, e um `ActivityIndicator` aparece por alguns segundos antes de trocar de tela.
