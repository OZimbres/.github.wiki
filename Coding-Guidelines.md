<div align=center name="readme-top">
    <h1>Coding Guidelines</h1>
</div>

Este documento define os padrões de codificação para todos os projetos. O objetivo é garantir a qualidade do software, facilitar a colaboração e aprimorar a eficiência do desenvolvimento.

---

# 📌 Table of Contents

- [Java](#java)
    - [Estrutura de Pastas](#estrutura-de-pastas)
    - [Classes](#classes)
    - [Métodos](#métodos)
    - [Variáveis](#variáveis)
        - [Variáveis Temporárias (`temp`)](#variáveis-temporárias-(temp))
        - [Objetos (`o`)](#objetos-(o))
        - [Parâmetros (`p`)](#parãmetros-(p))
        - [Arrays (`cArray`)](#arrays-(carray))
        - [Listas (`cList`)](#listas-(clist))
        - [Maps (`cMap`)](#maps-(cmap))
        - [Sets (`cSet`)](#sets-(cset))

---

# Java

## Estrutura de Pastas

## Classes

## Métodos

## Váriáveis

### Variáveis Temporárias (`temp`)

### Objetos (`o`)

Prefixar objetos com `o` ajuda a identificá-los rapidamente como instâncias de classes. Isso é útil para distingui-los de outras variáveis.

```Java
ObjetoExemplo oObjetoExemplo = new ObjetoExemplo();
```


### Parâmetros (`p`)

Prefixar parâmetros com `p` ajuda a diferenciar parâmetros de método de variáveis locais e campos de classe. Isso pode reduzir confusão e melhorar a legibilidade.

```Java
public void metodoExemplo (String pExemplo) {}
```

### Arrays (`cArray`)

Similar às listas, prefixar arrays com "cArray" deixa claro que a variável é um tipo de coleção, especificamente um array. O "c" significa "Coleção".

```Java
Exemplo[] cArrayExemplo = new Exemplo[10];
```

### Listas (`cList`)

Usar "cList" ao invés de apenas "l" garante que o prefixo seja descritivo e não ambíguo. O "c" significa "Coleção", deixando claro que a variável é um tipo de coleção, especificamente uma lista. Isso evita confusão com outras variáveis de uma única letra e mantém consistência com outros tipos de coleção.

```Java
List<Exemplo> cListExemplo = new ArrayList<>();
```

### Maps (`cMap`)

Prefixar maps com "cMap" indica que a variável é um tipo de coleção, especificamente um map. O "c" significa "Coleção".

```Java
Map<String, Exemplo> cMapExemplo = new HashMap<>();
```

### Sets (`cSet`)

Prefixar sets com "cSet" indica que a variável é um tipo de coleção, especificamente um set. O "c" significa "Coleção".

```Java
Set<Exemplo> cSetExemplo = new HashSet<>();
```


<p align="right"><a href="#readme-top">(back to top)</a></p>