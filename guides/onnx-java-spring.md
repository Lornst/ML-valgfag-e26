# ONNX-model i Java Spring Boot

Fra holdskemaet, [lektion 9](../lektioner/09-trees-onnx/README.md). Komplet eksempel: https://github.com/joneikholmkea/basicspring

## 1. Eksportér fra Colab
Brug `tf2onnx` til at konvertere Keras-modellen til `.onnx` ([Colab med AND og ONNX](https://colab.research.google.com/drive/1aJHzQlt0479DUpLjAlJQJA39IqzHmW_R)). Du kan inspicere resultatet i [Netron](https://netron.app/).

## 2. Maven-dependency
```xml
<dependency>
    <groupId>com.microsoft.onnxruntime</groupId>
    <artifactId>onnxruntime</artifactId>
    <version>1.20.0</version>
</dependency>
```

## 3. Java-metode til at forudsige
1. Indlæs `.onnx`-filen
2. Lav et `OrtEnvironment`
3. Lav en `OrtSession`
4. Skaf inputdata
5. Opret en `OnnxTensor` ud fra dataene
6. Forudsig med `session.run(...)`
7. Udskriv resultatet

Videoer: [AND-gate til Java Spring](https://go.screenpal.com/watch/cZfbFEVsPV4) · [Bankkunder til ONNX](https://go.screenpal.com/watch/cZfb31VsPAY)
