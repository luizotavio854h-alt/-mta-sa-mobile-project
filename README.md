
# MTA SA Mobile Aurora

Cliente multiplayer para Android que permite conectar dispositivos móveis a servidores existentes do **Multi Theft Auto: San Andreas (MTA:SA) para PC**.

O Aurora é baseado no MTA Neon e tem como objetivo levar a experiência multiplayer do MTA:SA para Android, permitindo que jogadores mobile participem da mesma infraestrutura de servidores utilizada pelos jogadores de PC.

---

[![Discord](https://img.shields.io/badge/Discord-Entrar%20no%20servidor-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/3rEsmBkxNJ)

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

![Architecture](https://img.shields.io/badge/Architecture-ARMv7--A%20%2832%20bits%29%20%2F%20ARMv8--A%20%2864%20bits%29-007ACC?style=for-the-badge)

![Team](https://img.shields.io/badge/Team-5%20Developers-8A2BE2?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-In%20Development-E6A23C?style=for-the-badge)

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
- Oferecer suporte às arquiteturas ARMv7-A e ARMv8-A.

---

## Requisitos

- Dispositivo Android compatível.
- Android 8.0 ou superior.
- Arquitetura ARMv7-A (32 bits) ou ARMv8-A (64 bits), conforme a versão compilada.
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

A organização abaixo representa uma estrutura de referência para o desenvolvimento no Android Studio. Os diretórios devem respeitar os caminhos reais utilizados pelo Gradle, CMake e JNI.

```text
MTA-SA-Mobile-Aurora/
│
├── app/
│   ├── build.gradle
│   │
│   └── src/
│       └── main/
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
│           │
│           ├── jniLibs/
│           │   ├── armeabi-v7a/
│           │   └── arm64-v8a/
│           │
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

### Arquiteturas Android

O projeto pretende oferecer suporte às seguintes arquiteturas:

| Arquitetura | ABI | Bits |
|---|---|---|
| ARMv7-A | `armeabi-v7a` | 32 bits |
| ARMv8-A | `arm64-v8a` | 64 bits |

O suporte efetivo depende da configuração do Gradle, NDK, bibliotecas nativas e dependências disponíveis para cada arquitetura.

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

> [!IMPORTANT]
> **REGRAS DE CONTRIBUIÇÃO**
>
> Contribuições para o MTA SA Mobile Aurora devem respeitar os objetivos, a organização e as condições de uso do projeto.
>
> **Como contribuir**
>
> 1. Faça um fork do repositório.
> 2. Crie uma branch para sua alteração.
> 3. Implemente a funcionalidade ou correção.
> 4. Teste suas alterações.
> 5. Faça commits claros e objetivos.
> 6. Envie um Pull Request explicando as modificações.
>
> **Diretrizes**
>
> - Mantenha o código organizado.
> - Preserve a compatibilidade com Android, JNI e C/C++.
> - Não envie credenciais ou informações privadas.
> - Não inclua materiais proprietários sem autorização.
> - Documente funcionalidades novas.
> - Informe problemas conhecidos.
>
> Todo Pull Request será analisado pela equipe, que poderá solicitar alterações antes da aprovação.

---

## Licença e condições de uso

> [!IMPORTANT]
> **LICENÇA E CONDIÇÕES DE USO**
>
> O MTA SA Mobile Aurora é um projeto independente.
>
> As partes originais desenvolvidas pela equipe Aurora somente poderão ser utilizadas, modificadas ou distribuídas conforme a autorização dos respectivos titulares.
>
> **Restrições de uso**
>
> - Não comercializar componentes proprietários sem autorização.
> - Não redistribuir versões modificadas de componentes proprietários sem autorização.
> - Não remover avisos de autoria e direitos autorais.
> - Não apresentar o Aurora como produto oficial da Rockstar Games ou do MTA.
> - Não utilizar marcas, nomes ou materiais de terceiros de maneira que sugira uma parceria ou aprovação inexistente.
>
> **Componentes de terceiros**
>
> Cada componente de terceiros permanece sujeito à sua licença original. Todos os avisos de direitos autorais e licenças devem ser preservados.
>
> **Licenciamento**
>
> Componentes derivados ou dependências sujeitos à GNU AGPL-3.0 e outras licenças continuam protegidos por suas respectivas condições. Esta seção não substitui nem anula essas licenças.
>
> As condições proprietárias descritas aqui aplicam-se somente aos componentes sobre os quais a equipe Aurora possui direitos suficientes para estabelecê-las.

---

## Equipe

O MTA SA Mobile Aurora é desenvolvido por:

| Integrante |
|---|
| Zyn |
| Ferreira |
| Abel |
| Coreia |
| Dubas |

---

## Status

O MTA SA Mobile Aurora permanece em desenvolvimento ativo.

Funcionalidades podem sofrer alterações, apresentar limitações ou ainda não estar disponíveis para uso em servidores públicos.

O objetivo da equipe é ampliar progressivamente a compatibilidade com servidores MTA:SA de PC e melhorar a estabilidade da experiência Android.

---

**MTA SA Mobile Aurora**  
Projeto independente de multiplayer MTA:SA para Android.
