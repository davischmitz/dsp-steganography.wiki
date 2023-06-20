* é a transformada correspondente à transformada contínua de wavelet para funções discretas. Esta transformada é utilizada para analisar sinais digitais, e também na compressão de imagens digitais

----

![image](https://github.com/alinenunessouza/dsp-steganography/assets/72985725/01d9596a-25e2-4888-b5e0-6bce21876014)

Figure 1 - DWT [2]

----

* Extração de características relevantes das imagens

* Wavelets de Daubechies possuem propriedades de localização espacial e frequencial, permitindo uma representação precisa de detalhes importantes

---

* can deal with discrete signal and can be implemented easily with digital circuit

* is a suitable and powerful tool to analyze non-stationary signal, and it is a mathematical tool to analyze signal both in time and frequency domains

* is defined as microscope in many fields. As we know, the signal is transformed to a complex exponential function and the result is a signal in the frequency domain in Fourier transform. Although short time Fourier transform is a time-frequency analysis tool, the time and frequency information is located by a uniform time window for all frequency ranges. 

* is not only a time-frequency but also a variable window size tool in different frequencies. In DWT, the signal is more detailed resolution at high frequencies when the window of time is short, but roughly at low frequencies when the window of time is long. 

* Every signal has its own characteristic, and there are many useful signals to be analyzed in our lives such as electroencephalogram (EEG), electro-oculogram (EOG), electrocardio (ECG). 

* There are many mother wavelets to be elected in DWT, and different mother wavelets are elected to analyze different signals. 

* discrete wavelet transform is superior to Fourier transform and short time Fourier transform

[1]

---

[1] Y. Wang, Z. Li, C. Wang, L. Feng and Z. Zhang, "Implementation of discrete wavelet transform," 2014 12th IEEE International Conference on Solid-State and Integrated Circuit Technology (ICSICT), Guilin, China, 2014, pp. 1-3, doi: 10.1109/ICSICT.2014.7021561.

[2] Yinxia Liu, Weidong Zhou, Qi Yuan and Shuangshuang Chen, "Automatic seizure detection using wavelet transform and SVM in long-term intracranial EEG", IEEE Transactions on Neural Systems and Rehabilition Engineering, vol. 20, no. 6, pp. 749-755, November. 2012 Available at: https://ieeexplore.ieee.org/document/7021561
