# Como executar os testes
Para executar os testes você precisa ter instalados o **mockoon** e o **Apache Jmeter.**

# Subindo o "back-end"
O Mockoon é usado para simular o servidor da rede Raízes do Nordeste.
1. Abra o Mockoon.
2. Vá em **File >   Open environment.**
3. Selecione o arquivo `mock-api-rdn localicado na pasta /mockoon` deste repositório.
4. Clique no botão **Play (Start server)**. O servidor estará rodando em `http://localhost:3000`.

# Testes no Jmeter

**Testes do checkout**
1. Abra o Apache JMeter.
2. Vá em **File > Open** e selecione um dos arquivos abaixo da pasta `/jmeter`:
 *   `checkout-disponivel.jmx`
 *   `checkout-indisponivel.jmx`
3. Certifique-se de que o Mockoon está rodando.
4. Clique no botão verde **Start** (Iniciar) no topo do JMeter.
5. Para ver os resultados, clique no listener **"View Results Tree"** (Ver Árvore de Resultados).


**Teste de Carga**

1. No JMeter, abra o arquivo `teste-de-carga.jmx`.
2. **Atenção:** Este arquivo está configurado com 500 Threads (Usuários). Certifique-se de que seu computador tem recursos suficientes para rodar o teste e que o Mockoon está ativo.
3. Clique no botão verde **Start**.
4. Clique no listener **"Relatório Agregado"** (Aggregate Report) na árvore da esquerda para acompanhar os tempos de resposta e a taxa de erro em tempo real.
