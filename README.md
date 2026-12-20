# Papi-Alarmes
# Meus Remédios 5.0.1

> App Android que lembra de tomar remédios com alarme e voz, registra "tomei / não tomei" e guarda o histórico. Feito para pessoas idosas e seus familiares.

## Sobre o projeto
Quem toma remédios de uso contínuo costuma esquecer um horário, não ouvir o alarme ou ficar em dúvida se já tomou. O **Meus Remédios** resolve isso com um alarme que toca mesmo com a tela bloqueada, fala em voz alta o nome do remédio, pede a confirmação e guarda tudo num histórico. A conta fica salva na nuvem: se o aplicativo for desinstalado, basta entrar de novo para recuperar os alarmes.

Este repositório publica **somente os instaladores (APK)**, na aba **Releases**. O código-fonte fica em um repositório privado.

## Funcionalidades
- Alarmes com dias da semana, prioridade (baixa, média, alta) e quantidade de comprimidos (com alerta acima de 3).
- Vários remédios no mesmo horário, com um único alarme e confirmação de cada um.
- Aviso 15 minutos antes; alarme em tela cheia, com som, vibração e **voz** (feminina ou masculina) que fala o horário e os remédios.
- Botão deslizante para registrar "tomei" (direita) ou "não tomei" (esquerda, com observação); botão para silenciar.
- Se ninguém responder, o alarme é adiado 10 minutos; se continuar sem resposta, fica registrado como "não atendido".
- Histórico por dia, com gráfico, linha do tempo e filtros por dia e por remédio.
- **Conta com login** (nome, idade, código identificador e senha) e **sincronização na nuvem** dos alarmes e do histórico.
- **Atualização automática**: o app verifica novas versões ao abrir (e em Ajustes → Atualização).
- Temas claro e escuro, 3 paletas de cores, menu fixo ou flutuante e cantos ajustáveis.

## Tecnologias utilizadas
- Kotlin e Android SDK (interface construída em código)
- AlarmManager, serviço em primeiro plano, TextToSpeech e PackageInstaller
- Firebase Authentication e Cloud Firestore
- GitHub Actions (compilação) e GitHub Releases (distribuição)

## Pré-requisitos
- Celular Android 8.1 ou mais novo
- Internet para criar a conta e para sincronizar (os alarmes funcionam sem internet)
- Um **código identificador** fornecido pelo administrador, para criar a conta

## Instalação
1. No celular, abra a aba **Releases** deste repositório e toque na versão mais recente.
2. Baixe o arquivo `.apk` e abra-o.
3. Se o Android pedir, permita "Instalar apps desconhecidos" para o navegador.
4. Toque em **Instalar**. Para atualizar, instale a nova versão por cima: seus dados são mantidos.

## Como usar
1. **Criar conta** na primeira abertura (ou **Entrar**, se já tiver conta).
2. Toque em **＋ Novo remédio**: informe o nome, a prioridade, a dose, o horário, os dias e o som.
3. Em **Ajustes → Alarme**, ative tudo o que estiver com ⬜ para o alarme tocar com a tela bloqueada, e use o teste de 10 segundos.
4. Quando o alarme tocar, deslize para a direita (tomei) ou para a esquerda (não tomei).
5. Veja o histórico na aba **Histórico**.
6. Em **Ajustes → Atualização**, toque em **Verificar atualização** para buscar uma versão nova.
