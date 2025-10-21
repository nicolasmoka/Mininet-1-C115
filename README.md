# Mininet-1-C115

1. Foi criada uma topologia linear com 6 switches e 6 hosts. Cada host está conectado a um switch, e os switches estão conectados em linha. A largura de banda dos links foi configurada para 25 Mbps.

**Comando:**
~~~
sudo mn --topo=linear,6 --mac --link=tc,bw=25
~~~

![alt text](mn_cm_1.png)

2. Verificamos os endereços IP e MAC do host h1. O IP atribuído foi 10.0.0.1 e o MAC foi 00:00:00:00:00:01.

**Comando:**
~~~
h1 ifconfig
~~~

![alt text](mn_cm_2.png)

3. Foi realizado um teste de conectividade entre todos os hosts da rede. O resultado mostrou que todos os hosts estão se comunicando corretamente, com 0% de perda de pacotes.

**Comando:**
~~~
pingall
~~~

![alt text](mn_cm_3.png)

4. O host h1 foi configurado como servidor TCP na porta 5555.

**Comando:**
~~~
iperf -s -p 5555
~~~

![alt text](mn_cm_4.png)

5. O host h2 foi configurado como cliente TCP e realizou um teste de desempenho por 15 segundos, gerando relatórios a cada segundo. A largura de banda observada foi próxima de 25 Mbps, conforme esperado.

**Comando:**
~~~
iperf -c 10.0.0.1 -p 5555 -t 15 -i 1
~~~

![alt text](mn_cm_5.png)


