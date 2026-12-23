# 🎓 Aprende con Infrastructure / Learn with Infrastructure

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Infrastructure** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo llevar trece aplicaciones a la nube con el presupuesto de un equipo de estudiantes?

## Paso 1: Poner el techo antes que la casa

El primer recurso creado fue un presupuesto con alertas. Todo lo demás se decidió sabiendo cuánto quedaba.

> **Aprendizaje clave:** el costo es un requisito de arquitectura, no una sorpresa de fin de mes.

## Paso 2: Escribir por qué, no solo qué

El código dice que hay dos nodos. El ADR dice por qué no son uno ni doce.

> **Aprendizaje clave:** dentro de seis meses nadie recordará la razón, salvo que esté escrita.

## Paso 3: Desconfiar del «éxito»

Una recarga que no recarga, un contenedor sano sin tablas, un plan que no migró nada. Todos dijeron que iba bien.

> **Aprendizaje clave:** comprueba el efecto, no el mensaje.

## 🧪 Ejercicios

1. Ejecuta `terraform validate` y localiza qué recurso define el presupuesto.
2. Elige un ADR y escribe una alternativa que falte.
3. Calcula cuánto costaría un servidor por servicio y compáralo con dos nodos.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---
---

# 🇺🇸 English

**Infrastructure** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you run thirteen applications in the cloud on a student budget?

## Step 1: Set the ceiling before the house

The first resource created was a budget with alerts. Everything else was decided knowing how much was left.

> **Key takeaway:** cost is an architecture requirement, not an end-of-month surprise.

## Step 2: Write why, not only what

The code says there are two nodes. The ADR says why they are not one or twelve.

> **Key takeaway:** in six months nobody will remember the reason unless it is written.

## Step 3: Distrust "success"

A reload that did not reload, a healthy container without tables, a plan that migrated nothing. All reported success.

> **Key takeaway:** check the effect, not the message.

## 🧪 Exercises

1. Run `terraform validate` and find the resource that defines the budget.
2. Pick an ADR and write an alternative it is missing.
3. Work out the cost of one server per service and compare it with two nodes.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).
