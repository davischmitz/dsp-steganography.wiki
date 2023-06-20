A Transformada de Fourier representa dados como uma soma de ondas de seno que não são localizadas no espaço ou tempo, essas ondas oscilam "para sempre".

Para analizar com precisão sinais e imagens que possuem mudanças abruptas, nós precisamos utilizar uma classe de funções que são bem localizadas no tempo e frequência: as wavelets.

----

Wavelet é uma onda de decaimento rápido com oscilação que tem média zero, ao contrário de sinusoides que se estendem ao infinito, uma onda existe por uma duração finita.

----

* função matemática que é usada para analisar sinais complexos e dados variáveis no tempo
* espécie de "pequena onda" que pode ser esticada ou comprimida para se ajustar a diferentes partes de um sinal
* pode capturar informações sobre diferentes escalas de tempo em um sinal
* ao usar wavelets, podemos decompor um sinal complexo em diferentes componentes de frequência e tempo, o que nos permite analisar e entender melhor as características desse sinal
* They have two basic properties: **scale** and **location**. Scale (or dilation) defines how “stretched” or “squished” a wavelet is. This property is related to **frequency** as defined for waves. Location defines where the wavelet is positioned in time (or space).
* Location is important because, unlike waves, wavelets are only non-zero in a short interval. Furthermore, when analyzing a signal we are not only interested in its oscillations, but where those oscillations take place [1].

![image](https://github.com/alinenunessouza/dsp-steganography/assets/72985725/17e5d8c5-005b-4163-8f7c-8cd48a73dbd6)

Figure 1 - Wavelet samples [2]

----

Discrete wave, onda discreta: 

- finitos pontos amostrais em um intervalo de tempo
- utilização de somatório para descobrir o número total de pontos
- modelo digital

Continuous wave, onda contínua: 

- infinitos pontos amostrais em um intervalo de tempo
- utilização de integral média para descobrir o número médio de pontos
- modelo eletrônico

----

[1]: Shawhin Talebi. The Wavelet Transform. 2020. Available at: https://towardsdatascience.com/the-wavelet-transform-e9cfa85d7b34

[2]: Continuum Mechanics. Wavelets. 2023. Available at: https://www.continuummechanics.org/wavelets.html.