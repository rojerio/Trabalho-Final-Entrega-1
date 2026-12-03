# PetCare

Aplicativo Flutter para tutores registrarem e acompanharem a saúde dos seus pets: consultas, vacinas e as clínicas veterinárias que frequentam. O app funciona sem internet e sincroniza com a nuvem (Supabase) quando a conexão volta.

| | |
| --- | --- |
| **Unidade Curricular** | Desenvolvimento para Dispositivos Móveis |
| **Professor** | Felipe Demarchi |
| **Avaliação** | Trabalho Final (AV3) |
| **Aluno** | Renan de Oliveira Jussiani (trabalho individual) |

---

## Sumário

1. [O problema e a proposta](#1-o-problema-e-a-proposta)
2. [Funcionalidades](#2-funcionalidades)
3. [Requisitos do trabalho](#3-requisitos-do-trabalho)
4. [Tecnologias](#4-tecnologias)
5. [Arquitetura](#5-arquitetura)
6. [Modelo de dados](#6-modelo-de-dados)
7. [Gerenciamento de estado com Cubit](#7-gerenciamento-de-estado-com-cubit)
8. [Banco local e offline-first](#8-banco-local-e-offline-first)
9. [Sincronização com o Supabase](#9-sincronização-com-o-supabase)
10. [Recursos nativos](#10-recursos-nativos)
11. [Estrutura de pastas](#11-estrutura-de-pastas)
12. [Como executar](#12-como-executar)
13. [Decisões técnicas](#13-decisões-técnicas)
14. [Limitações conhecidas](#14-limitações-conhecidas)

---

## 1. O problema e a proposta

A carteirinha de vacinação em papel se perde, as datas de reforço são esquecidas e o histórico de consultas fica espalhado entre clínicas diferentes, um problema que cresce para quem tem mais de um animal.

O PetCare centraliza esse histórico no celular. O tutor cadastra seus pets, as clínicas que frequenta, as consultas e as vacinas, com fotos de receitas e carteirinhas, e o app destaca as doses atrasadas e as que estão próximas.

## 2. Funcionalidades

- **Conta de usuário:** cadastro e login com e-mail e senha. A sessão fica salva no aparelho, então o app abre mesmo sem internet depois do primeiro login.
- **Pets:** nome, espécie, raça, sexo, nascimento, peso, observações e foto. A lista mostra a foto e a idade calculada; o detalhe mostra o histórico de consultas e vacinas.
- **Clínicas veterinárias:** telefone, endereço e localização (pelo GPS ou tocando no mapa). A lista é ordenada pela distância até o usuário, e há um mapa com todas as clínicas e um botão "Como chegar".
- **Consultas:** por pet, com clínica, data e hora, veterinário, motivo, diagnóstico, prescrição, valor e foto da receita ou do exame. Filtro por período (todas, últimos 30 dias, último ano).
- **Vacinas:** por pet, com lote, clínica (opcional), data de aplicação, próxima dose e foto da carteirinha. Cada vacina recebe uma situação (**Atrasada**, **Próxima**, **Em dia** ou **Dose única**), e as que exigem atenção aparecem primeiro.
- **Offline-first:** todas as operações funcionam sem internet. Um ícone na barra superior mostra o status da sincronização e quantos itens estão pendentes.

## 3. Requisitos do trabalho

| Requisito | Como foi atendido |
| --- | --- |
| Pelo menos 4 entidades com CRUD completo | Pet, Clínica, Consulta e Vacina, todas com cadastro, listagem, edição e remoção |
| Relacionamentos coerentes | Tutor 1:N Pet e Clínica · Pet 1:N Consulta e Vacina · Clínica 1:N Consulta e Vacina (opcional), com cascata e restrição no banco ([seção 6](#6-modelo-de-dados)) |
| Uso obrigatório de Cubit | 7 Cubits: `AuthCubit`, `SyncCubit`, `PetCubit`, `ClinicaCubit`, `ConsultaCubit`, `VacinaCubit` e `FormularioCubit` ([seção 7](#7-gerenciamento-de-estado-com-cubit)) |
| Tratamento de estados na UI | Toda lista trata `ListaInitial`, `ListaLoading`, `ListaLoaded`, `ListaEmpty` e `ListaError`; todo formulário trata `Saving`, `Saved` e `Error` |
| Offline-first | As telas leem sempre do banco local; as escritas ficam pendentes até sincronizar ([seção 8](#8-banco-local-e-offline-first)) |
| Banco de dados local | SQLite com `sqflite` |
| Sincronização / API | Supabase (REST, Auth e Storage), com envio dos pendentes ao reconectar ([seção 9](#9-sincronização-com-o-supabase)) |
| Recurso nativo relevante | Câmera e galeria (`image_picker`) e GPS + mapa (`geolocator`, `flutter_map`) ([seção 10](#10-recursos-nativos)) |

## 4. Tecnologias

| Área | Pacotes |
| --- | --- |
| Gerenciamento de estado | `flutter_bloc` |
| Banco local | `sqflite` (Android/iOS), `sqflite_common_ffi` (Windows), `sqflite_common_ffi_web` (web) |
| API e rede | `http`, `connectivity_plus` |
| Sessão e identificadores | `shared_preferences`, `uuid` |
| Câmera e arquivos | `image_picker`, `path_provider` |
| Localização e mapa | `geolocator`, `flutter_map` (OpenStreetMap), `latlong2`, `url_launcher` |
| Backend | Supabase: PostgreSQL + PostgREST, Auth e Storage |

## 5. Arquitetura

O código é dividido em três camadas, e cada uma só conversa com a vizinha:

```mermaid
flowchart LR
    V[Telas<br/>views/] -->|chama métodos| C[Cubits<br/>cubits/]
    C -->|emite estados| V
    C --> R[Repositórios<br/>repositories/]
    R --> DB[(SQLite<br/>database/)]
    S[SyncService<br/>services/] --> R
    S <-->|REST| API[(Supabase)]
    SC[SyncCubit] --> S
```

1. **Apresentação (`views/`):** telas e widgets. Reagem aos estados com `BlocBuilder`, `BlocListener` e `BlocConsumer` e não contêm regras de negócio.
2. **Estado e regras (`cubits/`):** validam os dados, aplicam as regras de negócio e emitem os estados.
3. **Dados (`repositories/` e `services/`):** leitura e escrita no SQLite e comunicação com o Supabase.

As dependências do usuário logado (repositórios, serviços e Cubits) são criadas uma vez no `main.dart` e distribuídas às telas com `MultiRepositoryProvider` e `MultiBlocProvider`.

Quando os dados mudam, seja por uma ação do usuário ou pela sincronização, a classe `EventosDados` avisa os Cubits por um `Stream`, e eles recarregam a lista do banco local.

## 6. Modelo de dados

```mermaid
erDiagram
    TUTOR ||--o{ PET : possui
    TUTOR ||--o{ CLINICA : cadastra
    PET ||--o{ CONSULTA : "tem (cascata)"
    PET ||--o{ VACINA : "tem (cascata)"
    CLINICA ||--o{ CONSULTA : "atende (restrito)"
    CLINICA |o--o{ VACINA : "aplica (opcional)"

    PET {
        uuid id PK
        uuid tutor_id FK
        text nome
        text especie
        text raca
        text sexo
        date data_nascimento
        real peso_kg
        text foto_url
    }
    CLINICA {
        uuid id PK
        uuid tutor_id FK
        text nome
        text telefone
        text endereco
        real latitude
        real longitude
    }
    CONSULTA {
        uuid id PK
        uuid pet_id FK
        uuid clinica_id FK
        timestamp data_hora
        text veterinario
        text motivo
        text diagnostico
        text prescricao
        real valor
        text foto_url
    }
    VACINA {
        uuid id PK
        uuid pet_id FK
        uuid clinica_id FK
        text nome
        text lote
        date data_aplicacao
        date proxima_dose
        text foto_url
    }
```

O **Tutor** é o usuário do Supabase Auth, e o seu `id` é o `tutor_id` de todos os registros. A **Consulta** liga o pet à clínica onde aconteceu, resolvendo na prática uma relação muitos-para-muitos entre Pet e Clínica.

| Relacionamento | Regra no banco | Efeito no app |
| --- | --- | --- |
| Pet → Consulta e Vacina | `ON DELETE CASCADE` | Remover um pet remove o histórico dele; o app avisa antes |
| Clínica → Consulta | `ON DELETE RESTRICT` | Uma clínica com consultas não pode ser removida; o app explica o motivo |
| Clínica → Vacina | `ON DELETE SET NULL` (opcional) | A vacina pode não ter clínica, por exemplo quando foi tomada numa campanha |

Além dos campos de negócio, toda tabela local tem quatro colunas de controle:

| Coluna | Função |
| --- | --- |
| `id` (UUID v4) | Gerado no próprio aparelho, para criar registros offline sem conflito de IDs |
| `updated_at` | Data da última alteração, usada para resolver conflitos |
| `sync_status` | `synced`, `pending_create`, `pending_update` ou `pending_delete` |
| `deleted` | Exclusão lógica, para propagar a remoção ao servidor antes de apagar de vez |

As fotos têm duas colunas: `foto_local` (caminho no aparelho, só no SQLite) e `foto_url` (endereço no Supabase Storage).

## 7. Gerenciamento de estado com Cubit

Cada funcionalidade tem o seu Cubit, e as regras de negócio ficam nele:

| Cubit | Responsabilidade e regras |
| --- | --- |
| `AuthCubit` | Login, cadastro (senha com 6 ou mais caracteres), logout e verificação da sessão salva |
| `PetCubit` | Nome e espécie obrigatórios; nascimento não pode estar no futuro; peso maior que zero; remoção leva o histórico junto |
| `ClinicaCubit` | Exige endereço ou localização; calcula a distância e ordena; bloqueia a remoção de clínica com vínculos |
| `ConsultaCubit` | Clínica e motivo obrigatórios; filtro por período |
| `VacinaCubit` | Próxima dose posterior à aplicação; ordena atrasadas e próximas primeiro |
| `SyncCubit` | Monitora a conexão e dispara a sincronização; informa o status e os pendentes |
| `FormularioCubit` | Ciclo de salvamento de qualquer formulário |

**Estados das listas** (`cubits/base/lista_state.dart`): uma `sealed class` com cinco estados. Como a classe é selada, o `switch` na tela precisa tratar todos eles, senão o código não compila.

```dart
sealed class ListaState<T> {}
class ListaInitial<T> extends ListaState<T> {}
class ListaLoading<T> extends ListaState<T> {}
class ListaLoaded<T>  extends ListaState<T> { final List<T> itens; }
class ListaEmpty<T>   extends ListaState<T> {}
class ListaError<T>   extends ListaState<T> { final String mensagem; }
```

Na tela (`views/pets/pet_list_page.dart`):

```dart
BlocBuilder<PetCubit, ListaState<Pet>>(
  builder: (context, state) => switch (state) {
    ListaInitial() || ListaLoading() => const EstadoCarregando(),
    ListaEmpty()                     => EstadoVazio(...),   // mensagem + botão de primeiro cadastro
    ListaError(:final mensagem)      => EstadoErro(...),    // mensagem + "Tentar novamente"
    ListaLoaded(:final itens)        => ListView.builder(...),
  },
)
```

**Estados dos formulários** (`cubits/base/formulario_cubit.dart`): `FormularioInitial`, `FormularioSaving` (botão desabilitado), `FormularioSaved` (volta à lista com aviso de sucesso) e `FormularioError` (mensagem de validação). As validações dos Cubits lançam uma `ValidacaoException` com uma mensagem amigável, que vira o estado de erro.

## 8. Banco local e offline-first

O banco local é o **SQLite** (`database/petcare_database.dart`), com as tabelas `pets`, `clinicas`, `consultas`, `vacinas` e `sync_meta`, e com as chaves estrangeiras ativadas (`PRAGMA foreign_keys = ON`). Ele é a **fonte principal** de dados: as telas nunca leem direto da API.

O `LocalRepository` (`repositories/local_repository.dart`) é uma classe genérica, usada pelas quatro entidades, que concentra a lógica offline:

| Operação | O que faz |
| --- | --- |
| `listar()` | Traz só os registros do usuário logado que não foram apagados |
| `salvar()` | Grava no SQLite e marca como `pending_create` (registro novo) ou `pending_update` (registro já sincronizado que foi editado) |
| `excluir()` | Se o registro nunca foi enviado, apaga na hora; se já foi, marca `deleted = 1` e `pending_delete` |
| `aplicarRemoto()` | Grava um registro vindo do servidor, aplicando a regra de conflito |

Cadastrar, editar e remover funcionam sem internet: a operação é gravada no SQLite e fica pendente. Na lista, um item pendente mostra uma nuvem laranja, e o ícone da barra superior mostra quantos itens aguardam envio. Fotos tiradas offline ficam salvas na pasta do app e são enviadas na sincronização.

A sessão do usuário fica no `shared_preferences` (`services/sessao_service.dart`), então o app abre logado mesmo sem internet.

## 9. Sincronização com o Supabase

O backend é o **Supabase**, consumido pela **API REST** com o pacote `http` (`services/supabase_api.dart`):

| Serviço | Endpoint | Uso |
| --- | --- | --- |
| Auth | `/auth/v1/signup` e `/auth/v1/token` | Cadastro, login e renovação do token |
| Database (PostgREST) | `/rest/v1/{tabela}` | As 4 tabelas, espelhando o banco local; envio por *upsert* |
| Storage | `/storage/v1/object/petcare/...` | Fotos de pets, receitas, exames e carteirinhas |

No servidor, a **Row Level Security** garante que cada usuário só lê e altera os registros com o próprio `tutor_id`. O access token expira em 1 hora: se a API responde 401, o app usa o refresh token para renovar e repete a requisição.

O `SyncService` (`services/sync_service.dart`) sincroniza em três etapas:

1. **Envio dos pendentes**, na ordem de dependência: clínicas e pets antes de consultas e vacinas. Se o registro tem uma foto tirada offline, ela sobe antes para o Storage.
2. **Envio das exclusões**, na ordem inversa: consultas e vacinas antes de pets e clínicas. Depois de apagar no servidor, o registro é removido do SQLite.
3. **Recebimento** dos registros alterados no servidor desde a última sincronização (data guardada na tabela `sync_meta`).

Em caso de conflito, vale a alteração mais recente pelo `updated_at` (*last write wins*). Se a sincronização falhar, os registros continuam pendentes para a próxima tentativa.

O `SyncCubit` usa o `connectivity_plus` para monitorar a conexão e dispara a sincronização:
- ao abrir o app;
- quando a internet volta;
- após cada alteração local, se houver conexão;
- ao tocar no ícone de nuvem.

## 10. Recursos nativos

| Recurso | Pacote | Uso na regra de negócio |
| --- | --- | --- |
| Câmera e galeria | `image_picker` | Foto do pet, foto da receita ou do exame na consulta e foto da carteirinha na vacina. A imagem é salva na pasta do app e enviada ao Storage na sincronização |
| GPS | `geolocator` | Marcar a localização da clínica ("Estou na clínica") e calcular a distância até cada clínica para ordenar a lista |
| Mapa | `flutter_map` + OpenStreetMap | Escolher o local da clínica tocando no mapa e ver todas as clínicas com a posição do usuário |
| Abrir rotas | `url_launcher` | Botão "Como chegar", que abre o Google Maps com a rota |

As permissões de câmera e localização são pedidas só no momento do uso. Se o usuário negar, o app continua funcionando: dá para informar o endereço por texto ou salvar sem foto.

## 11. Estrutura de pastas

```
lib/
├── main.dart                  Ponto de entrada: escolhe o SQLite da plataforma e monta as dependências
├── config/
│   └── supabase_config.dart   URL, chave e bucket do Supabase
├── models/                    Pet, Clinica, Consulta, Vacina, Usuario e SyncStatus (+ funções de data)
├── database/
│   └── petcare_database.dart  Criação das tabelas e controle da última sincronização
├── repositories/
│   ├── local_repository.dart  CRUD genérico com controle de sincronização
│   ├── pet_repository.dart    Remoção do pet com o histórico
│   ├── clinica_repository.dart Contagem de vínculos da clínica
│   ├── historico_repositories.dart Consultas e vacinas por pet
│   └── auth_repository.dart   Supabase Auth
├── services/
│   ├── supabase_api.dart      Cliente REST (upsert, exclusão, busca, upload de foto)
│   ├── sync_service.dart      As três etapas da sincronização
│   ├── sessao_service.dart    Sessão salva no aparelho
│   ├── eventos_dados.dart     Aviso de mudança de dados para os Cubits
│   ├── foto_service.dart      Câmera e galeria
│   └── localizacao_service.dart GPS e cálculo de distância
├── cubits/
│   ├── base/                  ListaState, ListaCubit, FormularioCubit e ValidacaoException
│   └── ...                    Auth, Sync, Pet, Clinica, Consulta e Vacina
└── views/
    ├── login_page.dart, home_page.dart
    ├── pets/                  Lista, formulário e detalhe (abas Consultas e Vacinas)
    ├── consultas/             Lista com filtro e formulário
    ├── vacinas/               Lista com situação e formulário
    ├── clinicas/              Lista por distância, formulário, mapa e seletor de local
    └── widgets/               Estados (carregando/vazio/erro), foto, campo de data, indicador de sync
supabase/
└── schema.sql                 Tabelas, Row Level Security e bucket de fotos
```

## 12. Como executar

### Pré-requisitos

- Flutter instalado (`flutter doctor` sem erros para Android)
- Um projeto no [Supabase](https://supabase.com) (o plano gratuito basta)
- Um celular Android ou um emulador com aceleração por hardware ativada

> O caminho da pasta do projeto **não pode ter acentos nem caracteres especiais** (como "ª"). O Gradle e o compilador do Dart falham nesses casos no Windows.

### Configurar o Supabase

1. Em **SQL Editor > New query**, cole o conteúdo de `supabase/schema.sql` e clique em **Run**. Isso cria as tabelas, as regras de segurança e o bucket `petcare`.
2. Em **Authentication > Sign In / Providers > User Signups**, deixe **Allow new users to sign up** ligado e **Confirm email** desligado.
3. Em **Project Settings > API**, copie a URL do projeto e a chave **publishable** (ou **anon**) para `lib/config/supabase_config.dart`. Nunca use a chave `secret` ou `service_role` no app.

> No plano gratuito, o Supabase pausa o projeto depois de cerca de uma semana sem uso. Se o login falhar com "Failed to fetch", abra o painel e clique em **Restore project**.

### Rodar em modo de desenvolvimento

```bash
flutter pub get
flutter run
```

As permissões de internet, rede, localização e câmera já estão no `android/app/src/main/AndroidManifest.xml`.

### Gerar o instalador (APK)

```bash
flutter build apk --release
```

O arquivo fica em `build/app/outputs/flutter-apk/app-release.apk`. Basta copiá-lo para o celular e instalar (permitindo "instalar apps desconhecidos").

### Roteiro de teste

1. Criar uma conta e fazer login.
2. Cadastrar uma clínica com "Estou na clínica" ou "Escolher no mapa".
3. Cadastrar um pet com foto.
4. No detalhe do pet, registrar uma consulta e uma vacina.
5. Conferir os registros em **Table Editor** no Supabase.
6. Ligar o modo avião, cadastrar algo (aparece a nuvem laranja), desligar o modo avião e ver o item sincronizar.
7. Tentar remover uma clínica que tem consultas: o app bloqueia.

## 13. Decisões técnicas

| Decisão | Motivo |
| --- | --- |
| **Cubit** em vez de Bloc | A tela chama um método e o Cubit emite um estado, sem classes de evento. Para CRUD é suficiente e mais simples, e continua sendo da Bloc Library |
| **`sealed class`** para os estados | O compilador obriga a tela a tratar todos os estados |
| **SQLite** em vez de Hive ou SharedPreferences | Os dados são relacionais, com chaves estrangeiras, cascata e restrição, que o SQLite trata direto |
| **UUID gerado no aparelho** | Permite criar registros offline sem depender do servidor e sem colisão de IDs entre aparelhos |
| **Exclusão lógica** (`deleted`) | A remoção feita offline precisa chegar ao servidor antes de o registro sumir do aparelho |
| **Update seguido de insert** em vez de `INSERT OR REPLACE` | O REPLACE apaga e recria a linha, o que dispararia a cascata e apagaria as consultas e vacinas do pet |
| **Last write wins** pelo `updated_at` | Regra de conflito simples e previsível para um app de uso pessoal |
| **REST com `http`** em vez do pacote `supabase_flutter` | Mantém o padrão usado na disciplina e deixa explícitas as chamadas à API |
| **OpenStreetMap** (`flutter_map`) | Gratuito e sem chave de API |
| Alerta e sincronização disparados por **evento** | A `EventosDados` separa mudanças locais (que disparam a sincronização) de mudanças vindas do servidor (que só recarregam as telas), evitando um ciclo infinito |

## 14. Limitações conhecidas

- Na versão web, fotos não são suportadas, e o banco local exige rodar antes `dart run sqflite_common_ffi_web:setup`.
- No Windows, a câmera não está disponível (a galeria funciona).
- Uma remoção feita em um aparelho não é apagada automaticamente em outro aparelho do mesmo usuário; a sincronização baixa apenas registros criados ou alterados.
- O plano gratuito do Supabase pausa o projeto após um período sem uso.
