# Lista de tarefas com API

Estudo de consumo de API REST com JavaScript puro, sem framework, feito em agosto de 2025. É uma lista de tarefas que guarda tudo numa API simulada no [MockAPI](https://mockapi.io).

![Tela da lista de tarefas](todolist-img.png)

## O que faz

- Lista as tarefas buscadas na API, com mensagem enquanto carrega e aviso quando não há nenhuma
- Adiciona uma tarefa pelo formulário (POST)
- Marca e desmarca a tarefa como concluída, salvando na API (PUT)
- Exclui a tarefa depois de pedir confirmação (DELETE)

## Como foi feito

- `fetch` com async/await e try/catch em cada chamada
- Um único listener na lista trata os cliques em excluir e nos checkboxes (delegação de eventos)
- Ao marcar uma tarefa, a tela muda na hora; se a API falhar, a mudança é desfeita e aparece um aviso
- Depois de adicionar ou excluir, a lista é buscada de novo na API

## Como rodar

Abra o `index.html` no navegador. As tarefas ficam na API do MockAPI, que precisa estar no ar.
