# 🪨📄✂️ JokenPo Android

Aplicativo mobile do jogo **Pedra, Papel e Tesoura (JokenPo)** desenvolvido em **Java para Android**, com interface gráfica interativa, sistema de rodadas e placar em tempo real.

---

## 📌 Sobre o projeto

Este projeto foi desenvolvido com o objetivo de praticar:

* Desenvolvimento Android com Java
* Manipulação de eventos (onClick)
* Atualização dinâmica da interface (TextView e ImageView)
* Lógica de jogos
* Controle de estado (rodadas e placar)

O jogo permite que o usuário jogue contra o computador em um sistema de **5 rodadas**, exibindo o vencedor ao final.

---

## 🎮 Funcionalidades

* ✅ Escolha entre Pedra, Papel ou Tesoura
* 🤖 Jogada aleatória do computador
* 📊 Sistema de placar (Jogador vs PC)
* 🔁 Controle de rodadas (melhor de 5)
* 🏆 Resultado final automático
* 🔄 Botão para reiniciar o jogo
* 🎨 Interface com imagens e animações

---

## 🧠 Lógica do jogo

As regras seguem o padrão clássico:

* Pedra vence Tesoura
* Tesoura vence Papel
* Papel vence Pedra
* Escolhas iguais resultam em empate

O jogo contabiliza os resultados ao longo de 5 rodadas e exibe o campeão ao final.

---

## 🛠️ Tecnologias utilizadas

* Java
* Android SDK
* Android Studio
* XML (layouts)
* Biblioteca `Random` (para jogadas do PC)

---

## 📱 Estrutura do projeto

```
JoKenPo/
│
├── app/
│   ├── java/br/gov/sp/cps/jokenpo/
│   │   └── MainActivity.java
│   │
│   ├── res/
│   │   ├── layout/
│   │   │   └── activity_main.xml
│   │   │
│   │   ├── drawable/
│   │   │   ├── pedra.png
│   │   │   ├── papel.png
│   │   │   ├── tesoura.png
│   │   │   └── padrao.png
│   │   │
│   │   └── values/
│   │
│   └── AndroidManifest.xml
```

---

## ▶️ Como executar o projeto

### Pré-requisitos

* Android Studio instalado
* Emulador ou dispositivo físico

### Passos

```bash
# Clone o repositório
git clone https://github.com/RuanSMeira/JoKenPo.git

# Abra no Android Studio
# Aguarde o Gradle sincronizar

# Execute o app
```

---

## 🔄 Fluxo do jogo

1. Usuário escolhe uma opção (pedra, papel ou tesoura)
2. O sistema gera uma escolha aleatória para o PC
3. O resultado da rodada é exibido
4. O placar é atualizado
5. Após 5 rodadas:

   * 🏆 O vencedor é exibido
6. O usuário pode reiniciar o jogo

---

## 👨‍💻 Autor

**Ruan Silva Meira**

🔗 GitHub: https://github.com/RuanSMeira

---
