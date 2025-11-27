# 📱 MoveU – Aplicativo de Carona Colaborativa Universitária

O **MoveU** é um aplicativo desenvolvido para conectar estudantes da mesma instituição que desejam compartilhar caronas de forma segura, eficiente e econômica.  
Seu propósito é melhorar a mobilidade no campus, reduzir custos, diminuir o trânsito e incentivar a colaboração entre alunos.

---

## 🚀 Funcionalidades

- Cadastro de motoristas e passageiros  
- Criação e solicitação de caronas  
- Filtros por horário e bairro  
- Aceitar/recusar passageiros  
- Histórico de viagens  
- Edição de perfil  
- Autenticação via JWT  
- Persistência de login  
- Integração com WhatsApp após uma carona ser aceita  
- Interface fluida e intuitiva  

---

## 🧩 Arquitetura do Sistema

O MoveU foi desenvolvido com arquitetura **Cliente-Servidor** e comunicação via **API REST**.

### 🔧 Backend – Python, Django e DRF

- Estrutura MVT (Model-View-Template)  
- Autenticação via **JWT (Simple JWT)**  
- Serializers, ViewSets e endpoints padronizados  
- ORM para manipulação do banco relacional  
- Admin do Django habilitado para gerenciamento  
- Banco relacional **SQLite** (desenvolvimento)

### 📱 Frontend – Flutter

- Interface multiplataforma (Android e iOS)  
- Alta performance com Skia/Impeller  
- Gerenciamento de estado com **Provider**  
- Requisições HTTP usando **Dio + Interceptors**  
- Armazenamento local com **SharedPreferences**

---

## 🗂 Principais Telas

- Login / Registro  
- Feed de Caronas Disponíveis  
- Minhas Caronas Criadas / Solicitadas  
- Perfil do Usuário  
- Histórico de Viagens  

---

## 🏗 Principais Classes e Componentes

### Backend – Models
- `User`  
- `DriverProfile`  
- `RideRequest`  
- `UserSchedule`  

### API – DRF
- `AuthViewSet`  
- `CaronaViewSet`  
- `SolicitacaoViewSet`  

### Frontend – Flutter
- Providers: `AuthProvider`, `RideProvider`  
- Models Dart: `UserModel`, `RideModel`, `DriverModel`  
- ApiService com Dio + Interceptors  

---

## 🧪 Testes

### Backend
- Testes unitários com Django Test Framework  
- Casos validados:  
  - Impedir solicitar carona da própria oferta  
  - Impedir solicitação quando não há vagas  

### Frontend
- Testes manuais no Android Studio  
- Testes em dispositivos físicos  
- Verificação de responsividade e fluidez  

---

## 🔥 Desafios e Soluções

### Integração com Google Maps  
Complexa para o MVP → deixada para melhorias futuras.

### Chat interno  
Implementação complexa → substituído por redirecionamento automático ao WhatsApp.

---

## 📉 Limitações da Versão Atual

- Sem rastreamento GPS em tempo real  
- Sem chat dentro do aplicativo  
- Correspondência de caronas baseada apenas em horário e bairro  

---

## 💡 Melhorias Futuras

- Integração com Google Maps (rotas e distâncias)  
- Chat em tempo real (WebSocket + Django Channels)  
- Sistema de avaliação entre usuários  
- Rastreamento GPS ao vivo  
- Notificações push  

---

## 👥 Equipe de Desenvolvimento

- Geovany Alves Santos  
- Iago Hora de Jesus  
- Marcus Antônio Teixeira dos Santos Viana  
- Matheus Bento Pimentel Duarte Santana  
- Pedro Guilherme Carneiro Santos  
- Victor Santos Ferreira Nascimento  

---

## 📜 Licença

Este projeto está sob a licença MIT.
