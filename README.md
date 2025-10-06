# Pet Hotel

Aplicativo de gestão de Pets em um hotel desenvolvida com Flutter, Nodejs e SQLite.

## 🚀 Funcionalidades

- **Gerenciamento de Pets**: Criação, edição e administração de Pets;
- **Gestão de Tutores**: Sistema de cadastro, edição e exclusão de Tutores;
- **Cálculo de Diárias**: Cálculo automático de diárias até o momento, e caso houver data final, de diárias previstas;
- **Interface Moderna**: Interface responsiva e de fácil entendimento

## 🛠️ Tecnologias

- [Node.js] - (https://nodejs.org/pt)
- [Flutter] - (https://flutter.dev/)

## ⚙️ Configuração

**⚠️ IMPORTANTE**: Esteja certo de que têm os programas nescessários (Node.js, Flutter, AndroidStudio, etc...).

### 2. Preparar conexão com Banco de Dados
No pasta API\server execute:

```bash
npx ts-node src/server.ts
```
Em um Prompt de comando digite `ipcongig`, depois copie o `Endereço IPV4`;
Abra a pasta `.../PetHotel/PetShop/lib`

```
PetHotel/PetShop/lib
├── Modelos/            # Modelos dos objetos
└── Telas               # Telas aparentes pro usuário
```
Na pasta Telas abra os arquivos que comece com `tela_cad`, `tela_edit` e a `tela_principal`.
Procure por uma linha escrita `final String _baseUrl` e cole o seu IPv4 no campo "000.000.000"

### 3. Executar o Projeto

```bash
flutter run
```

## 📁 Estrutura do Projeto

```
PetHotel/
├── API/server/src         # BackEnd
│   └── Database/          # Conexão com o banco de Dados
├── PetShop/Lib            # FrontEnd
│   ├── Modelos/            # Modelos dos objetos
└── └── Telas               # Telas aparentes pro usuário
```

## 🔧 Scripts Disponíveis

- `npm run dev` - Inicia o servidor de desenvolvimento
- `npm run build` - Constrói a aplicação para produção
- `npm run start` - Inicia o servidor de produção
- `npm run lint` - Executa o linter (Biome)
- `npm run format` - Formata o código (Biome)

