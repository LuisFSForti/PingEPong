# PingEPong

**PingEPong** é um jogo arcade single-player desenvolvido como parte da disciplina **Práticas Profissionais III**.

O jogador controla uma **nave defensora**, cuja missão é proteger uma nave aliada contra inimigos que se aproximam. Ao colidir com a nave aliada, a nave defensora ganha velocidade, permitindo interceptar e destruir mais inimigos.

## Jogabilidade

- Controle a nave defensora para proteger a nave aliada.
- Intercepte as naves inimigas que se aproximam.
- Colidir com a nave aliada aumenta a velocidade da nave defensora, permitindo destruir mais adversários.
- Sobreviva e mantenha a nave aliada protegida!

## Download

O APK para Android está disponível na pasta [`android_build`](android_build/).

Baixe o arquivo APK e instale-o em um dispositivo Android. Como o aplicativo é distribuído independentemente da Google Play Store, o Android ou o Google Play Protect pode exibir um alerta de segurança durante a instalação.

**Plataforma:** Android  
**Orientação:** Paisagem (Landscape)

## Tecnologias

- Java
- [LibGDX](https://libgdx.com/)
- Gradle

## Estrutura do Projeto

```text
PingEPong/
├── android/          # Inicialização e configurações do Android
├── core/             # Sem código relevante para a versão atual
├── desktop/          # Sem código relevante para a versão atual
├── android_build/    # APK compilado para Android
├── gradle/
├── build.gradle
└── settings.gradle
```

## Compilação

Para compilar e instalar a versão Android, execute os seguintes comandos na raiz do projeto:

```powershell
.\gradlew.bat clean
.\gradlew.bat android:assembleDebug
.\gradlew.bat android:installDebug
```

---

*PingEPong foi desenvolvido como um projeto acadêmico para a disciplina Práticas Profissionais III.*