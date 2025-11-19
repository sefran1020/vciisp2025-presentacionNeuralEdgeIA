# Neural Networks for Solving PDEs on Edge Computing Platforms

Presentación para el **V Congreso Internacional de Innovación Social y Productiva (VCIISP 2025)**

📅 26-29 Noviembre 2025 | Lambayeque, Perú

## Autores

- **Segundo F. Segura Altamirano** - UNPRG
- **Diana M. Castro Cárdenas** - UNPRG

## Descripción

Esta presentación resume la investigación sobre el uso de Redes Neuronales Informadas por Física (PINNs) para resolver Ecuaciones Diferenciales Parciales (EDPs) elípticas en plataformas de computación en el borde (Edge Computing).

### Hallazgos principales:

- **Precisión**: Error de 10⁻⁴ con ratio 7:1 entrenamiento/verificación
- **Velocidad**: 8-12 ms de inferencia en NVIDIA Jetson Nano
- **Eficiencia**: ~1W consumo constante, temperatura <32°C
- **Configuración óptima**: 5 capas, 50 neuronas, optimizador Adamax

## Plataformas evaluadas

| Plataforma | Procesador | Latencia | Consumo |
|------------|------------|----------|---------|
| NVIDIA Jetson Nano | GPU | 8-12 ms | ~1.0 W |
| ASUS Tinker Edge T | TPU | 8-10 ms | ~0.4 W |
| Raspberry Pi 4 | CPU | 20-60 ms | 0.6-1.8 W |

## Ver presentación

🔗 **GitHub Pages**: [Ver presentación en línea](https://sefran1020.github.io/vciisp2025-presentacionNeuralEdgeIA)

## Artículo completo

El artículo completo está publicado en IEEE Access:
- **DOI**: 10.1109/ACCESS.2024.0429000
- **Archivo**: [access.pdf](access.pdf)

## Estructura del repositorio

```
├── index.html              # Presentación principal
├── access.pdf              # Artículo completo
├── logoCabecera.png        # Logo header
├── logoFoot.png            # Logo footer
├── figuras/                # Figuras del artículo
│   ├── lagarisSolucion.jpeg
│   ├── pinnSolucion.png
│   ├── PinnSol.png
│   ├── matEquipos.png
│   └── ...
└── fotos/                  # Fotos de autores
    ├── fcoSegura.png
    └── diana.jpeg
```

## Tecnologías

- HTML5 / CSS3
- JavaScript (navegación de slides)
- TensorFlow / TensorFlow Lite
- PyTorch

## Licencia

© 2025 Segundo F. Segura Altamirano & Diana M. Castro Cárdenas - UNPRG

---

**Contacto**: sseguraal@unprg.edu.pe | dcastroc@unprg.edu.pe
