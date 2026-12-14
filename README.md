# Aplicativo de Detecção e Classificação de Doenças em Folhas de Café Arábica

Este projeto foi desenvolvido para atender à demanda do PAVIC-LAB, fornecendo uma solução mobile que implementa um de seus trabalhos em visão computacional: a detecção e classificação de doenças em folhas de café arábica. O aplicativo visa auxiliar agricultores e pesquisadores na identificação precoce de doenças, como Rust, Miner, Phoma e Cercospora, reduzindo perdas e aumentando a produtividade.

## Tecnologias Utilizadas
O aplicativo foi desenvolvido na linguagem Dart, utilizando o framework Flutter, que permite a criação de interfaces multiplataforma com alta performance. Para a comunicação entre o aplicativo e o servidor, foi utilizada a FlaskAPI, garantindo uma integração eficiente. Durante o desenvolvimento, o ngrok foi empregado para testes locais, simulando um ambiente de produção.

## Funcionalidades
O sistema utiliza redes neurais convolucionais (CNNs) treinadas com imagens de folhas de café, obtidas a partir da junção de dois datasets JMuBEN e JMuBEN2, permitindo a detecção e classificação de doenças com alta precisão. Essa abordagem possibilita uma análise rápida e confiável, comparável à de um especialista em agronomia.

## Benefícios
Com uma interface intuitiva e acessível, a solução facilita a análise fitossanitária, reduzindo o tempo necessário para inspeções manuais e aumentando a precisão na detecção de doenças. Dessa forma, o aplicativo contribui para a melhoria da produtividade e sustentabilidade da cafeicultura, oferecendo uma ferramenta de baixo custo e alta eficiência.

## Configuração

O repositório **não** guarda chaves nem endereços de servidor. Antes de rodar, configure:

### 1. Login com Google (Firebase)
O app abre na tela de login, que usa Firebase Auth + Google Sign-In. O arquivo com a chave do Firebase, `android/app/google-services.json`, fica fora do Git (`.gitignore`) e nunca deve ser enviado ao repositório.

1. No [Console do Firebase](https://console.firebase.google.com/), crie (ou abra) um projeto e adicione um app Android com o pacote `com.example.flutter_application`.
2. Em **Authentication > Método de login**, ative o **Google**.
3. Cadastre a impressão digital SHA-1 do app (Configurações do projeto > Seus apps). Para obter a do modo debug: `cd android && ./gradlew signingReport`.
4. Baixe o `google-services.json` e salve em `android/app/google-services.json`.

A chave do Firebase para apps (`AIza...`) vai dentro do APK e identifica o projeto. Por isso, proteja o projeto restringindo a chave no Google Cloud Console (somente o app Android e as APIs usadas) e usando regras de segurança no Firebase.

### 2. Servidor de diagnóstico (Flask)
O endereço do servidor fica em `lib/screens/image_gallery_screen.dart`:

```dart
Uri.parse('https://seu-servidor/diagnose')
```

Troque `seu-servidor` pelo endereço do seu servidor (use `https`). Para testes com ngrok, use a URL gerada pelo ngrok e não a envie ao repositório.

O servidor recebe a imagem no campo `image` e responde `{"diagnosis": "..."}`.

### 3. Executar

```bash
flutter pub add http
flutter pub get
flutter run
```

`flutter pub add http` é necessário porque o pacote `http` não está no `pubspec.yaml`.

## Autores

Lucas Carvalho e Igor Melo (PAVIC-LAB).
