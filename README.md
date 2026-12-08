# Visualizador 3D - Júpiter (NASA)

Este repositório contém um visualizador web interativo em HTML e os modelos tridimensionais oficiais do planeta **Júpiter**, disponibilizados pelo programa *NASA Solar System Exploration*.

## 📁 Arquivos do Projeto

* **`jupiter.html`**: Página web construída com o componente `<model-viewer>` para renderizar o planeta em 3D diretamente no navegador e habilitar o suporte a Realidade Aumentada (AR).
* **`jupiter.glb` (~11 MB)**: Modelo 3D no formato *glTF Binary*. Otimizado para carregamento rápido na web, renderização em navegadores desktop/Android e edição em softwares como Blender, Unity ou Unreal Engine.
* **`jupiter.usdz` (~1.5 MB)**: Modelo 3D no formato *Universal Scene Description* (compactado). Utilizado nativamente por dispositivos Apple (iPhone/iPad) para visualização em Realidade Aumentada via *Apple AR Quick Look*.

## 🚀 Como Executar

Por políticas de segurança dos navegadores (CORS), os modelos locais não são carregados ao abrir o arquivo HTML diretamente pelo explorador de arquivos. Para visualizar:

1. Clone este repositório:
   ```bash
   git clone https://github.com
   ```
2. Inicie um servidor local na pasta do projeto (exemplo com Python):
   ```bash
   python -m http.server 8000
   ```
3. Acesse `http://localhost:8000/jupiter.html` no seu navegador.

*(Dica: Você também pode ativar o **GitHub Pages** nas configurações deste repositório para acessar o visualizador online diretamente pelo celular).*

## 📄 Créditos e Licença

* **Fonte dos Modelos 3D:** [NASA Science - Jupiter 3D Model](https://nasa.gov)
* **Créditos:** NASA / JPL-Caltech.
* **Diretrizes de Uso:** De acordo com as [Diretrizes de Uso de Mídia da NASA](https://nasa.gov), os modelos 3D são disponibilizados gratuitamente para fins educacionais e informativos. Este projeto é independente e não possui afiliação, patrocínio ou endosso oficial da NASA.
