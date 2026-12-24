# Meus Remédios

> App Android que lembra de tomar remédios com alarme e voz, registra "tomei / não tomei", guarda o histórico e permite que um familiar acompanhe de perto. Feito para pessoas idosas e seus familiares.

**Versão atual: V6-Beta (6.0.0-beta)**

## Sobre o projeto
Quem toma remédios de uso contínuo costuma esquecer um horário, não ouvir o alarme ou ficar em dúvida se já tomou. O **Meus Remédios** resolve isso com um alarme que toca mesmo com a tela bloqueada, fala em voz alta o nome do remédio, pede a confirmação e guarda tudo num histórico. A conta fica salva na nuvem: se o aplicativo for desinstalado, basta entrar de novo para recuperar os alarmes.

Este repositório publica **somente os instaladores (APK)**, na aba **Releases**. O código-fonte fica em um repositório privado.

## Novidades da V6-Beta

### Alarmes e cuidado com a saúde
- **Dose perdida:** se a dose passou e ninguém registrou, o app avisa e deixa marcado no histórico.
- **Aviso antes do horário:** notificação antes do alarme (padrão de 10 minutos, configurável).
- **Estoque de comprimidos:** o app desconta a cada dose tomada e avisa quando está acabando. Ao repor, é só informar quantos foram colocados.
- **Início e fim do tratamento:** o alarme só toca dentro do período informado.
- **Horário e fuso:** se o celular mudar de hora ou de fuso, os alarmes são reagendados sozinhos.
- **Widget:** mostra na tela inicial o próximo remédio.
- **Aviso médico** na primeira abertura: o app ajuda a lembrar, mas não substitui a orientação do médico.

### Histórico e relatórios
- Corrigir ou **apagar um registro antigo** direto no histórico.
- **Relatório para o médico** em PDF (7, 30 ou 90 dias) ou **Tudo**.
- **Extrair tudo em planilha (CSV)**, com todos os registros, para abrir no Excel.

### Conta, perfil e privacidade
- **Cadastro completo:** nome, data de nascimento (`00/00/0000`), e-mail, celular `(12) 34567-8901` e senha. O código convite é **opcional** (serve para trazer alarmes prontos).
- **Entrar por nome, e-mail ou celular**, com "Esqueci minha senha" por e-mail.
- **Perfil:** altere nome, nascimento, e-mail e celular. Quem tem conta antiga recebe um aviso para completar o cadastro, e os dados são atualizados no banco.
- **Indicador de sincronização:** mostra quando foi a última vez que os dados foram para a nuvem.
- **Excluir conta** e todos os dados, a qualquer momento.
- **Política de privacidade** dentro do app (LGPD).

### Acompanhamento (modo cuidador)
- O paciente gera um **código de acompanhamento** (vale 24 horas) e o cuidador o digita no próprio celular.
- O cuidador vê o dia, o histórico e pode **editar os alarmes** do paciente; é avisado se uma dose não for tomada.
- O paciente pode remover um cuidador quando quiser.

### Modo administrador
- Painel com todos os usuários e os códigos convite (criar, ver quem usou).
- **Editar o perfil de qualquer usuário** (nome, nascimento, celular e código convite) e enviar link para redefinir a senha.
- Ver o histórico e editar os alarmes de cada usuário.

### Visual e organização
- **Tela infinita:** o app ocupa a tela inteira, inclusive atrás das barras e do notch.
- **Visual 100% próprio:** diálogos, avisos, calendário, seleção de horário, listas e campos seguem as cores do tema escolhido (nada genérico do Android).
- **Espaçamentos revisados** e layout que se adapta ao tamanho da tela (celulares pequenos, grandes e tablets).
- **Menu ⋮ com 3 áreas:**
  - **Perfil:** dados da conta, sincronização, relatório, senha, sair e excluir.
  - **Acompanhamento:** cuidadores, pessoas que você acompanha e administrador.
  - **Ajustes:** design, lista, aviso antes do horário, voz, atualização, política e verificação do que o app precisa para funcionar.
- **Máscaras automáticas** de data e celular ao digitar.
- Relatório de falhas (Crashlytics) para o desenvolvedor corrigir problemas mais rápido.

## Funcionalidades de sempre
- Alarmes com dias da semana, prioridade (baixa, média, alta) e quantidade de comprimidos (com alerta acima de 3).
- Vários remédios no mesmo horário, com um único alarme e confirmação de cada um.
- Alarme em tela cheia, com som, vibração e **voz** (feminina ou masculina) que fala o horário e os remédios.
- Botão deslizante para registrar "tomei" (direita) ou "não tomei" (esquerda, com observação); botão para silenciar.
- Se ninguém responder, o alarme é adiado 10 minutos; se continuar sem resposta, fica registrado como "não atendido".
- Histórico por dia, com gráfico, linha do tempo e filtros por dia e por remédio.
- **Atualização automática:** o app verifica novas versões ao abrir (e em Ajustes → Atualização).
- Temas claro e escuro, 3 paletas de cores, menu fixo ou flutuante e cantos ajustáveis.

## Tecnologias utilizadas
- Kotlin e Android SDK (interface construída em código, com componentes próprios)
- AlarmManager, serviço em primeiro plano, WorkManager, TextToSpeech e PackageInstaller
- Firebase Authentication, Cloud Firestore e Crashlytics
- GitHub Actions (compilação) e GitHub Releases (distribuição)

## Pré-requisitos
- Celular Android 8.1 ou mais novo
- Internet para criar a conta, sincronizar e acompanhar (os alarmes funcionam sem internet)
- Um **código convite** é opcional: sem ele a conta começa vazia e você cadastra os próprios remédios

## Instalação
1. No celular, abra a aba **Releases** deste repositório e toque na versão mais recente.
2. Baixe o arquivo `.apk` e abra-o.
3. Se o Android pedir, permita "Instalar apps desconhecidos" para o navegador.
4. Toque em **Instalar**. Para atualizar, instale a nova versão por cima: seus dados são mantidos.

## Como usar
1. **Criar conta** na primeira abertura (ou **Entrar**, se já tiver conta) e ler o aviso importante.
2. Toque em **＋ Novo remédio**: informe o nome, a prioridade, a dose, o estoque (opcional), o horário, os dias, o período do tratamento e o som.
3. Em **⋮ → Ajustes**, ative tudo o que estiver com ⬜ para o alarme tocar com a tela bloqueada, e use o teste de 10 segundos.
4. Quando o alarme tocar, deslize para a direita (tomei) ou para a esquerda (não tomei).
5. Veja e corrija o histórico na aba **Histórico**.
6. Para um familiar acompanhar: **⋮ → Acompanhamento** → gerar código, e o familiar digita o código no celular dele.
7. Para levar ao médico: **⋮ → Perfil → Meus dados** → gerar PDF ou extrair tudo em planilha.
8. Em **⋮ → Ajustes → Atualização**, toque em **Verificar atualização** para buscar uma versão nova.

## Aviso importante
O Meus Remédios é um auxiliar de lembrete. Ele **não substitui** a orientação do médico nem de outro profissional de saúde. Em caso de dúvida sobre doses ou horários, consulte quem prescreveu.

## Privacidade
Os dados (cadastro, alarmes e histórico) ficam na sua conta, protegidos por regras de acesso. Você pode pedir correção ou excluir tudo a qualquer momento em **⋮ → Perfil**. A política completa está em **⋮ → Ajustes**.
