# ⚡ Execução Sequencial vs. Concorrente (Multithreading)

Repositório desenvolvido para a disciplina de **Sistemas Operacionais / Programação Concorrente** do curso de **Engenharia da Computação** da **Universidade Veiga de Almeida (UVA) - Campus Tijuca**.

## 📋 Sobre o Projeto

Este projeto compara o tempo de resposta entre a **execução sequencial** e a **execução concorrente (com Threads)** ao lidar com tarefas simuladas de Entrada e Saída (*I/O-bound*).

### ⚙️ Tarefas Simuladas
O algoritmo executa três rotinas com tempos distintos de latência:
* **Consulta ao sensor:** `2.0 s`
* **Leitura do banco de dados:** `1.0 s`
* **Envio do relatório:** `3.5 s`

### 📊 Resultados Esperados
* **Modo Sequencial:** As tarefas rodam uma após a outra. O tempo total é a soma das durações (`~6.5 s`).
* **Modo Concorrente (`threading.Thread`):** As tarefas são iniciadas simultaneamente. O tempo total acompanha apenas a tarefa mais demorada (`~3.5 s`), otimizando o tempo de espera.

## 🚀 Tecnologias Utilizadas
* **Python 3**
* Biblioteca padrão `threading` e `time` (com `time.perf_counter()` para medição de alta precisão)

## 🎓 Informações Acadêmicas
* **Instituição:** Universidade Veiga de Almeida (UVA) - Campus Tijuca
* **Curso:** Engenharia da Computação
