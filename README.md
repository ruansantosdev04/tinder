<img width="3600" height="2246" alt="capa" src="https://github.com/user-attachments/assets/5d51e6dd-c3c3-4509-aafb-82c0f636711a" />
<img width="2800" height="1200" alt="fluxo-navegacao" src="https://github.com/user-attachments/assets/ad200510-8df5-44b2-96be-52955b981ebb" />

Esse foi um dos meus primeiros projetos com React Native. A ideia era simples: pegar um app que eu conheço bem, o Tinder, e tentar reproduzir as telas do jeito mais parecido possível, só para treinar a parte visual.

Fiz a tela de entrada com os botões de login, a tela de e-mail e senha, o feed com o card de perfil e os botões de curtir/recusar, a edição de perfil e a parte de matches e mensagens. Nada funciona de verdade por trás, não tem backend nem login real, o foco foi aprender layout com Flexbox, navegação entre telas e como separar as coisas em componentes (o cabeçalho e o rodapé, por exemplo, são reaproveitados em várias telas).

Apanhei um pouco para posicionar os elementos em cima da foto na Home e para deixar o rodapé igual em todas as telas, mas foi justamente aí que mais aprendi. Também coloquei umas animações simples na entrada com o react-native-animatable, que deixaram o app com uma cara bem mais "de verdade".

Se eu voltar nesse projeto, quero adicionar o swipe nos cards e conectar com um backend para ter cadastro e matches de verdade.

### Tecnologias que usei

- **React Native (0.73) com React 18:** a base do app. Todas as telas são componentes funcionais em JavaScript, montados com os componentes nativos do React Native: `View`, `Text`, `Image`, `ImageBackground` (a foto do card na Home), `TextInput` (formulários e busca), `TouchableOpacity` (todos os botões), `FlatList` (a lista de campos do perfil) e `SafeAreaView`. Toda a estilização foi feita com `StyleSheet` e Flexbox, sem nenhuma biblioteca de UI pronta.

- **Expo (SDK 50):** usei para criar e rodar o projeto sem precisar configurar Android Studio ou Xcode. Testei direto no celular pelo app Expo Go, e o `expo-status-bar` controla a barra de status.

- **React Navigation (Native Stack):** cuida da navegação entre as 5 telas. Criei um `Routes.js` com o `createNativeStackNavigator`, escondi o cabeçalho padrão em todas as telas (para usar o meu próprio) e uso o hook `useNavigation` nos botões para trocar de tela.

- **react-native-animatable:** as animações de entrada. O logo aparece girando (`flipInY`) na tela inicial, e os formulários sobem (`fadeInUp`) ou entram pela lateral (`fadeInLeft`), com um pequeno atraso entre eles.

- **react-native-vector-icons:** todos os ícones do app. Misturei vários pacotes para chegar perto do visual original: Fontisto (a chama do Tinder), Ionicons (coração, estrela, X e raio na Home), AntDesign (setas, Google e Facebook), FontAwesome (chat e usuário), MaterialCommunityIcons, SimpleLineIcons e Entypo.

- **React Native Web + React DOM:** permitem que o mesmo código rode no navegador com `npm run web`, além de Android e iOS.

- **Babel:** configuração padrão do Expo (`babel-preset-expo`) para compilar o JavaScript.

Na organização, separei as telas na pasta `pages/` e os componentes reaproveitados (cabeçalho e rodapé) em `Components/`. As imagens dos perfis e o logo ficam em `assets/`.
