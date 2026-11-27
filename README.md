[descricoes.md](https://github.com/user-attachments/files/35520565/descricoes.md)
<img width="3600" height="2246" alt="capa" src="https://github.com/user-attachments/assets/5d51e6dd-c3c3-4509-aafb-82c0f636711a" />
<img width="2800" height="1200" alt="fluxo-navegacao" src="https://github.com/user-attachments/assets/ad200510-8df5-44b2-96be-52955b981ebb" />
# Tinder Clone — Descrições

## 1. README (pronto para colar no repositório)

```markdown
# Tinder Clone 🔥

Recriação da interface do Tinder em **React Native + Expo**, focada na parte visual e na navegação entre telas.

![Capa](./docs/capa.png)

## ✨ Telas

| Tela | O que tem |
|------|-----------|
| **Boas-vindas** | Logo com animação de entrada e botões de login social (Google, Facebook, telefone) |
| **Login** | Formulário de e-mail e senha com animações `fadeInLeft` / `fadeInUp` |
| **Home** | Card de perfil com foto, nome, idade, tag de intenção e botões de ação (voltar, recusar, super like, curtir, boost) |
| **Editar perfil** | Foto de perfil e lista de campos editáveis (interesses, intenção, pronomes, altura, idiomas) montada com `FlatList` |
| **Chat** | Busca, novos matches, curtidas e lista de mensagens |

## 🧭 Navegação

Welcome → Login → Home. A partir da Home, o rodapé leva para **Perfil** e **Chat**, e as duas telas têm botão de voltar.

![Fluxo](./docs/fluxo-navegacao.png)

## 🛠️ Tecnologias

- React Native 0.73 + Expo SDK 50
- React Navigation (Native Stack)
- react-native-animatable
- react-native-vector-icons
- react-native-web (também roda no navegador)

## ▶️ Como rodar

    npm install
    npm start        # abre o Expo (use o app Expo Go no celular)
    npm run web      # roda no navegador

## 📁 Estrutura

    ├── App.js              # NavigationContainer
    ├── Routes.js           # Stack com as 5 telas
    ├── Components/
    │   ├── Cabecalho.js    # header com logo
    │   └── Rodape.js       # barra de navegação inferior
    └── pages/
        ├── Welcome.js
        ├── Login.js
        ├── Home.js
        ├── Perfil.js
        └── Chat.js

> Projeto de estudo: só interface, sem backend nem autenticação real.
```

---

## 2. Descrição para portfólio

**Tinder Clone — App mobile em React Native**

Recriei a interface do Tinder para praticar desenvolvimento mobile com React Native e Expo. O app tem 5 telas: boas-vindas com login social, login, feed de perfis, edição de perfil e área de matches/mensagens. A navegação usa React Navigation (stack) com uma barra inferior reutilizável. As animações de entrada são feitas com react-native-animatable. Componentizei o cabeçalho e o rodapé, montei listas dinâmicas com `FlatList` e trabalhei bastante a estilização com `StyleSheet` e Flexbox. O mesmo código roda em Android, iOS e no navegador.

**Stack:** React Native · Expo · React Navigation · JavaScript

---

## 3. Post curto para LinkedIn

Mais um projeto de estudo concluído! 📱🔥

Recriei a interface do Tinder com **React Native + Expo** para praticar desenvolvimento mobile:
✅ 5 telas: boas-vindas, login, feed de perfis, edição de perfil e chat
✅ Navegação com React Navigation
✅ Animações com react-native-animatable
✅ Componentes reutilizáveis e layout com Flexbox
✅ Roda em Android, iOS e web

O próximo passo é dar vida a ele: swipe nos cards, autenticação e backend real.

Código no GitHub: github.com/ruansantosdev04/tinder

#ReactNative #Expo #JavaScript #MobileDevelopment #Frontend

---

## 4. Uma linha (currículo / bio do repositório)

Clone da interface do Tinder em React Native + Expo, com 5 telas, navegação em stack e animações.
