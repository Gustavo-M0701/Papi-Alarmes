# Papi-Alarmes
# Meus Remédios V4.1-Beta

É um app Android que lembra de tomar remédios com alarme, voz, registro de "tomei / não tomei" e histórico. Funciona **sem internet e sem conta**, e tudo fica guardado só no celular.

## Navegação
- **Cabeçalho:** só o nome da página (Alarmes, Histórico, Ajustes), sem cor de fundo, com **⋮** no canto que abre "Ajustes". Em Ajustes e Design aparece a seta de voltar.
- **Menu embaixo:** Alarmes e Histórico, **fixo** ou **flutuante** (você escolhe).
- **Arrastar para os lados** alterna entre Alarmes e Histórico.

## Tela Alarmes
- **"Próximo alarme em 3h e 52m"**, centralizado no topo, com o nome do remédio.
- **Lista de verificação:** mostra o que falta liberar no celular para o alarme tocar (notificações, alarmes exatos, tela cheia, pop-up sobre outros apps, bateria, permissões do fabricante). Some da tela inicial quando tudo está ✅.
- **🔗 Remédios no mesmo horário:** cartão com **Registrar todos**. Some quando você registra ou o horário passa.
- **Cartão de cada remédio:**
  - horário grande, com lápis e lixeira do lado oposto;
  - nome, etiquetas de prioridade e dose, dias da semana;
  - status de hoje;
  - botão **✔ Registrar tomado** em largura total.
- **Ordem da lista:** Prioridade (padrão), Horário ou **Próximo** (o mais perto fica no topo, destacado, com a próxima dose).

## Criar e editar remédio
- **Nome** com a primeira letra sempre maiúscula.
- **Vários remédios no mesmo horário** de uma vez, cada um com nome, prioridade (baixa, média, alta) e dose.
- **Dose:** de 1 a 20 comprimidos. Acima de 3 aparece um aviso e uma confirmação ao salvar.
- **Horário:** duas rodas verticais (horas e minutos). Avisa se já há outro remédio no mesmo horário.
- **Repetir:** popup com Todos os dias, Segunda a sexta, Fins de semana ou Personalizado (só este abre os dias).
- **Som:** popup com sons do celular (com prévia), música do aparelho, **sem som** ou som padrão.
- O teclado só abre ao tocar num campo e some ao tocar fora ou arrastar a tela.

## Quando o alarme toca
- **15 minutos antes:** notificação de aviso, uma só para o horário.
- **No horário:**
  - toca o som escolhido, no **volume de alarme** (só sobe se estiver no zero), e vibra;
  - **a voz fala**: *"Agora é a hora de tomar remédio das 8 horas e 30 minutos. Precisa ser tomado o remédio: …"*;
  - o toque abaixa enquanto a voz fala e ela repete a cada ~12 s;
  - funciona com a tela bloqueada ou com outro app aberto (o pop-up exige a permissão de sobrepor apps).
- **Tela do alarme:**
  - fundo na cor da paleta e horário pulsando;
  - um cartão por remédio, em ordem de prioridade, com **✔ Tomei** e **✖ Não tomei**;
  - **botão deslizante:** direita = tomei, esquerda = não tomei (abre o campo de observação), toque = silenciar;
  - **ícone de alto-falante** no canto para silenciar;
  - campo de observação grande, e confirmação de quantidade quando há mais de 3 comprimidos.
- **Notificação** com os botões Tomei (todos), Não tomei e Silenciar.
- **Sem resposta:** toca por 2 minutos, adia sozinho para 10 minutos depois do horário (sem registrar) e toca de novo. Se ninguém responder, grava **"NÃO ATENDIDO"**.
- **Registrar antes** (botão no cartão) faz o alarme de hoje não tocar.

## Histórico
- **Semana:** dias completos viram ✔ verde (os seguidos se juntam), parcial tem anel amarelo, nada tomado fica cinza, hoje tem anel forte.
- Filtros por **dia** (calendário) e por **remédio**.
- Cada dia é um cartão que abre e mostra um **gráfico** (tomou / não tomou / não atendido), a porcentagem e a linha do tempo com horários e motivos.

## Ajustes
- **Design do aplicativo:** tema claro/escuro, **3 paletas** (Verde Saúde & Calma, Azul Clínico & Conforto, Esmeralda & Âmbar Acolhedor), posição do menu, deslizar entre páginas, faixa do próximo alarme e arredondamento dos cantos.
- **Lista de alarmes:** a ordem da tela inicial.
- **Voz do alarme:** ativar ou desativar, feminina ou masculina, **ouvir exemplo** e escolher entre as vozes instaladas.
- **Alarme:** a lista de verificação e o **teste de 10 segundos**, que simula 2 remédios.

## Dados e instalação
- **Salvamento:** guarda remédios, histórico e ajustes no próprio aparelho. Desinstalar apaga tudo, porque ainda não há conta nem nuvem.
- **Ícone:** despertador com comprimido, na lista de apps e em versão simplificada nas notificações.
- **Atualização por cima:** o app é assinado com chave fixa, então as versões novas instalam por cima mantendo os dados.
