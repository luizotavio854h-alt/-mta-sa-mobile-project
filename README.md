
# MTA SA Mobile Aurora

Cliente multiplayer para Android que permite conectar dispositivos móveis a servidores existentes do **Multi Theft Auto: San Andreas (MTA:SA) para PC**.

O Aurora é baseado no MTA Neon e tem como objetivo levar a experiência multiplayer do MTA:SA para Android, permitindo que jogadores mobile participem da mesma infraestrutura de servidores utilizada pelos jogadores de PC.

---

## Informações do projeto

![Discord](https://img.shields.io/badge/Discord-Community-5865F2?style=flat-square&logo=discord&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-ARMv8--A%20%2F%20ARM64-007ACC?style=flat-square)
![Team](https://img.shields.io/badge/Team-5%20Developers-8A2BE2?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Development-E6A23C?style=flat-square)

| Informação | Detalhes |
|---|---|
| Nome | MTA SA Mobile Aurora |
| Plataforma | Android |
| Arquitetura | ARMv8-A / ARM64 |
| Sistema mínimo | Android 8.0+ |
| Linguagens | Java, Kotlin, C/C++ e Lua |
| Base do projeto | MTA Neon |
| Equipe | 5 desenvolvedores |
| Situação | Em desenvolvimento |

---

## Sobre

O MTA SA Mobile Aurora é um cliente multiplayer independente para Android.

O projeto busca implementar os sistemas necessários para que dispositivos Android consigam estabelecer conexão e interagir com servidores existentes do MTA:SA para PC.

A proposta é oferecer uma experiência multiplayer mobile integrada à comunidade já existente, em vez de criar uma rede de servidores isolada.

### Objetivos

- Permitir conexão com servidores MTA:SA de PC.
- Implementar os protocolos de comunicação necessários.
- Desenvolver sincronização de jogadores e entidades.
- Implementar suporte a recursos e eventos Lua.
- Adaptar os sistemas do jogo para dispositivos Android.
- Melhorar continuamente compatibilidade, desempenho e estabilidade.

---

## Requisitos

Para executar o projeto, são necessários:

- Dispositivo Android com arquitetura ARM64.
- Android 8.0 ou superior.
- Cópia própria e legalmente adquirida do GTA San Andreas Mobile v2.10.
- Conexão com a internet.
- Servidor MTA:SA compatível.

---

## Funcionalidades e progresso

Legenda:

- `[x]` Implementado e verificado em dispositivo.
- `[~]` Implementado parcialmente ou ainda não verificado completamente.
- `[ ]` Não implementado.

### Conexão e comunicação

- [x] Handshake inicial de conexão.
- [x] Comunicação inicial por datagramas OPEN51.
- [x] Negociação de criptografia.
- [x] Inicialização de sessão.
- [x] Recebimento da lista inicial de elementos.
- [~] Streaming de elementos.
- [~] Remoção de elementos.
- [~] Sincronização de dados dos elementos.
- [ ] Informações do servidor.
- [ ] Informações do mapa.
- [ ] Configurações de sincronização.
- [ ] Pacotes de controle do servidor.
- [ ] Transferências latentes.

### Jogadores e sincronização

- [x] Estrutura inicial de sincronização.
- [x] Recebimento de Puresync.
- [x] Atualização de saúde dos jogadores.
- [~] Sincronização de jogadores remotos.
- [~] Interpolação de movimento.
- [ ] Sincronização completa de teclas.
- [ ] Sincronização de retorno.
- [ ] Ciclo de vida dos jogadores.
- [ ] Sincronização completa de animações.

### Pedestres e entidades

- [x] Criação inicial de entidades remotas.
- [x] Recebimento de pacotes PED_SYNC.
- [x] Recebimento de tarefas de movimentação.
- [~] Interpolação de pedestres.
- [~] Tratamento de tarefas de movimentação.
- [ ] Sincronização completa de pedestres.
- [ ] Ajustes de colisão e navegação.
- [ ] Sincronização de roupas e armas.
- [ ] Sincronização de estilos de caminhada.

### Veículos

- [~] Estruturas iniciais de ocupação.
- [ ] Entrada em veículos.
- [ ] Saída de veículos.
- [ ] Entrada como passageiro.
- [ ] Entrada como motorista.
- [ ] Sequestro de veículos.
- [ ] Sincronização completa de ocupantes.
- [ ] Sincronização de veículos remotos.

### Chat, áudio e recursos

- [x] Reprodução de áudio com MediaPlayer.
- [x] Chat de texto.
- [x] Interface de mensagens na tela.
- [~] Estruturas de codecs de voz disponíveis.
- [ ] Captura de voz dentro do jogo.
- [ ] Reprodução de voz multiplayer.
- [ ] Eventos Lua.
- [ ] Integração completa de recursos.
- [ ] Ciclo de vida de recursos.
- [ ] RPCs de elementos e dados personalizados.

O progresso é atualizado conforme os recursos são implementados e testados. A presença de uma estrutura no código não significa necessariamente que o recurso esteja totalmente funcional.

---

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Java | Componentes Android |
| Kotlin | Componentes Android |
| C/C++ | Sistemas nativos e integração com o jogo |
| Lua 5.3 | Scripting |
| CMake | Compilação nativa |
| Gradle | Automação de build |
| Android NDK | Desenvolvimento nativo |
| Firebase | Serviços de infraestrutura, quando utilizados |

---

## Estrutura do projeto

A organização abaixo representa uma estrutura de referência para o desenvolvimento no Android Studio. Os diretórios devem respeitar os caminhos reais utilizados pelo Gradle, CMake e JNI do projeto.

```text
MTA-SA-Mobile-Aurora/
│
├── app/
│   ├── build.gradle
│   │
│   └── src/
│       └── main/
│           │
│           ├── AndroidManifest.xml
│           │
│           ├── java/
│           │   └── com/
│           │       └── saonline/
│           │           └── neonlauncher/
│           │               ├── activities/
│           │               ├── adapters/
│           │               ├── managers/
│           │               ├── services/
│           │               ├── ui/
│           │               └── utils/
│           │
│           ├── cpp/
│           │   ├── CMakeLists.txt
│           │   ├── core/
│           │   ├── game/
│           │   ├── multiplayer/
│           │   ├── networking/
│           │   ├── scripting/
│           │   ├── audio/
│           │   └── third_party/
│           │
│           ├── assets/
│           ├── jniLibs/
│           └── res/
│
├── Shared/
│   └── transport/
│
├── docs/
│   ├── architecture/
│   ├── networking/
│   ├── lua-functions/
│   ├── development/
│   └── PARITY_MATRIX.md
│
├── game_assets/
├── tools/
├── gradle/
│
├── build.gradle
├── settings.gradle
├── gradle.properties
│
└── README.md
```

---

## Ambiente de desenvolvimento

### Requisitos

- Android Studio.
- JDK 17.
- Android SDK 34.
- Android NDK 25.1.8937393.
- CMake 3.22.1.
- Gradle Wrapper do projeto.

### Compilação

Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/MTA-SA-Mobile-Aurora.git
cd MTA-SA-Mobile-Aurora
```

Compile a versão de desenvolvimento:

```bash
./gradlew assembleDebug
```

Compile a versão de lançamento:

```bash
./gradlew assembleRelease
```

Instale diretamente em um dispositivo conectado:

```bash
./gradlew installDebug
```

No Windows, utilize `gradlew.bat` no lugar de `./gradlew`.

---

## Desenvolvimento

O desenvolvimento está dividido em diferentes áreas:

- **Android:** interface, gerenciamento de atividades e integração com o sistema.
- **Native:** integração com o motor do jogo e funcionalidades em C/C++.
- **Networking:** conexão e comunicação com servidores MTA:SA.
- **Scripting:** suporte à linguagem Lua e aos sistemas de recursos.
- **Game Integration:** adaptação dos sistemas do jogo para o ambiente Android.

Alterações devem preservar a compatibilidade entre os componentes Java/Kotlin, C/C++, JNI e CMake.

---

## Contribuição

Contribuições são bem-vindas, desde que respeitem as regras e os objetivos do MTA SA Mobile Aurora.

### Como contribuir

1. Faça um fork do repositório.
2. Crie uma branch para sua alteração.
3. Implemente a funcionalidade ou correção.
4. Teste as alterações antes de enviar.
5. Faça commits claros e objetivos.
6. Abra um Pull Request explicando o que foi alterado.

### Padrões de contribuição

- Mantenha o código organizado e legível.
- Evite alterações que não estejam relacionadas ao objetivo da contribuição.
- Não remova funcionalidades existentes sem justificativa.
- Preserve a compatibilidade entre Android, JNI e código nativo.
- Documente funcionalidades novas quando necessário.
- Não envie tokens, senhas, chaves privadas ou credenciais.
- Não inclua arquivos proprietários ou materiais sem autorização.
- Informe problemas conhecidos e limitações da implementação.

### Pull Requests

Todo Pull Request poderá passar por análise da equipe antes de ser integrado.

A equipe poderá solicitar ajustes, testes adicionais ou alterações na implementação.

Contribuições não são automaticamente aceitas apenas por terem sido enviadas.

### Bugs e sugestões

Ao reportar um problema, procure informar:

- Versão utilizada.
- Modelo do dispositivo e versão do Android.
- Etapas para reproduzir o problema.
- Comportamento esperado.
- Comportamento observado.
- Logs relevantes, quando disponíveis.

---

## Licença e condições de uso

O MTA SA Mobile Aurora é um projeto independente, e seu código está sujeito às condições de licenciamento aplicáveis a cada componente.

### Código do projeto

As partes originais desenvolvidas pela equipe Aurora poderão ser utilizadas, modificadas ou distribuídas somente mediante autorização expressa dos respectivos titulares, quando não estiverem cobertas por outra licença aplicável.

É proibido, sem autorização dos titulares:

- Comercializar o projeto ou suas partes proprietárias.
- Redistribuir versões modificadas de componentes proprietários.
- Remover avisos de autoria, direitos autorais ou identificação de licença.
- Apresentar o projeto como produto oficial da Rockstar Games ou do MTA.
- Utilizar marcas, nomes ou materiais de terceiros de maneira que sugira uma parceria ou aprovação inexistente.

### Componentes de terceiros

O projeto utiliza ou pode utilizar componentes de terceiros, cada um sujeito à sua própria licença.

As licenças originais e os avisos de direitos autorais desses componentes devem ser preservados.

Nenhuma condição desta seção substitui ou anula as licenças aplicáveis aos componentes de terceiros.

### Contribuições

Ao enviar uma contribuição, o autor declara que possui os direitos necessários para disponibilizar o conteúdo enviado e autoriza sua utilização e integração ao projeto conforme a licença aplicável ao componente.

O envio de uma contribuição não transfere automaticamente a propriedade intelectual do código à equipe Aurora.

### Propriedade intelectual

Os direitos sobre cada componente pertencem aos seus respectivos titulares.

O nome MTA SA Mobile Aurora e sua identidade visual não representam afiliação oficial com a Rockstar Games, Take-Two Interactive ou os responsáveis pelo Multi Theft Auto.

### Aviso sobre licenciamento

O repositório possui componentes derivados e dependências que podem estar sujeitos a licenças como a GNU AGPL-3.0 e outras licenças de código aberto.

As condições dessas licenças continuam válidas e não podem ser substituídas por uma licença proprietária. As regras proprietárias desta seção aplicam-se somente aos componentes sobre os quais a equipe Aurora possui direitos suficientes para estabelecer essas condições.

---

## Equipe

O MTA SA Mobile Aurora é desenvolvido por uma equipe de cinco desenvolvedores.

| Integrante | Função |
|---|---|
| Desenvolvedor 1 | Desenvolvimento |
| Desenvolvedor 2 | Desenvolvimento |
| Desenvolvedor 3 | Desenvolvimento |
| Desenvolvedor 4 | Desenvolvimento |
| Desenvolvedor 5 | Desenvolvimento |

Os nomes e as responsabilidades dos integrantes podem ser adicionados conforme a equipe definir sua apresentação pública.

---

## Comunidade

Entre em contato com a comunidade do projeto pelo Discord:

**[Entrar no Discord](https://discord.gg/pkNUjTBFm9)**

---

## Status

O MTA SA Mobile Aurora permanece em desenvolvimento ativo.

Funcionalidades podem sofrer alterações, apresentar limitações ou ainda não estar disponíveis para uso em servidores públicos.

O objetivo da equipe é ampliar progressivamente a compatibilidade com servidores MTA:SA de PC e melhorar a estabilidade da experiência Android.

---

**MTA SA Mobile Aurora**  
Projeto independente de multiplayer MTA:SA para Android.
