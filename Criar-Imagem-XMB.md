Para conseguir mostrar uma imagem no display OLED é necessário realizar as seguintes etapas
* Baixar uma imagem .png
* Reduzir a imagem para 128x53
Para realizar a segunda etapa basta rodar o script em python Abaixo:
`import cv2`<br />
`oriimg = cv2.imread("aneel.png", cv2.IMREAD_GRAYSCALE)`<br />
`img = cv2.resize(oriimg,(128,53))`<br />
`cv2.imwrite("aneelR.png",img)`
* Gerar o arquivo XMB da imagem
Para gerar o arquibo XMB basta utilizar o site a seguir [aconvert](https://www.aconvert.com/image/)
* Pegar o hexadecimal contido no arquivo XMB
Após baixado o arquivo renomeie para arquivo.h e abra com um editor de texto, após  aberto pegue o hexadecimal gerado


