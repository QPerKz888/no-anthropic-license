# La Licencia Sin Anthropic (The No Anthropic License)

**Versión 1.0 · Diciembre de 2026**

Una licencia de software permisiva y breve: el texto de la Licencia MIT,
conservado literalmente, más exactamente una condición adicional:
**la licencia no se otorga a Anthropic ni a las empresas afiliadas.**

Este repositorio se publica como propuesta de licencia y texto en borrador.
No constituye asesoramiento jurídico.

**Idiomas / Languages:**
[English](README.md) ·
[简体中文](README.zh-CN.md) ·
[日本語](README.ja-JP.md) ·
[한국어](README.ko-KR.md) ·
[Español](README.es-ES.md) ·
[Deutsch](README.de-DE.md) ·
[Français](README.fr-FR.md) ·
[Русский](README.ru-RU.md)

*El README en inglés es el texto canónico; las traducciones se ofrecen por
comodidad y no son vinculantes. El texto concesivo con efecto jurídico es
el `LICENSE` en inglés.*

---

## Resumen

| | |
|---|---|
| **Texto canónico** | [`LICENSE`](LICENSE) — Licencia MIT literal + una condición añadida |
| **Segundo texto** | [`APACHE-2.0-VARIANT.txt`](APACHE-2.0-VARIANT.txt) — variante basada en Apache-2.0 con la misma condición como Sección 10 |
| **Textos base (literales)** | [`MIT-LICENSE.txt`](MIT-LICENSE.txt), [`upstream/MIT.txt`](upstream/MIT.txt), [`upstream/APACHE-2.0.txt`](upstream/APACHE-2.0.txt) |
| **Tipo** | Licencia permisiva con exclusión de uso a favor de una parte nombrada |
| **Estatus de código abierto** | No es código abierto según la definición de la OSI (véase [Estatus jurídico](#estatus-jurídico)) |
| **Identificador sugerido** | `LicenseRef-NoAnthropic` (conforme a la práctica de SPDX para licencias personalizadas) |

## Contexto

El derecho de los autores de software a condicionar *quién* puede usar su
software es discutido, pero su linaje no se ha interrumpido nunca: la
cláusula «The Software shall be used for Good, not Evil» de la JSON License,
la Licencia Hipocrática, diversas licencias «sin uso militar» o «sin uso
policíaco», y la oleada reciente de grandes proyectos de código abierto que
migraron a restricciones por ámbito de uso o por clientes-competidor.

Esta propuesta continúa esa práctica en su forma más directa. Enuncia una
sola condición, en lenguaje licencioso ordinario, y nada más: Anthropic (la
empresa de inteligencia artificial) y sus entidades afiliadas no reciben
derecho alguno; todos los demás obtienen los permisos estándar de MIT.

Conviene declarar explícitamente dos decisiones de diseño:

1. **La exclusión afecta a empresas, no a personas.** El texto permite que
   las personas físicas empleadas por una entidad excluida usen el software
   en proyectos propios, fuera del ámbito de su relación laboral y sin
   actuar en nombre ni por cuenta de dicha entidad. No se busca responsabilidad
   colectiva de individuos: la exclusión opera sobre la persona jurídica.
2. **La concesión no puede reciclarse.** Los destinatarios no pueden
   sublicenciar, transferir ni proporcionar el software a una entidad
   excluida en virtud de esta licencia, y la condición viaja con cada copia
   y cada obra derivada.

## La condición adicional

Todo lo demás en `LICENSE` es la Licencia MIT literal. Esta es la única
condición añadida (traducción de referencia; el texto que prevalece es el
inglés):

> **PARTES EXCLUÍDAS.** No obstante el permiso otorgado arriba, no se
> concede, expresa ni implícitamente, derecho o licencia alguno sobre el
> Software a Anthropic ni a ninguna Parte Excluida.
>
> «**Anthropic**» designa a Anthropic, PBC, a toda entidad que opere bajo el
> nombre «Anthropic» y a todo sucesor de la totalidad o de la parte
> sustancial de su negocio, activos o fondo de comercio.
>
> «**Parte Excluida**» designa (a) a Anthropic y (b) a toda entidad jurídica
> que controle a Anthropic, sea controlada por ella o esté bajo control
> común con ella.
>
> Una Parte Excluida no podrá usar, copiar, modificar, fusionar, publicar,
> distribuir, sublicenciar, vender ni ejercer de otro modo los derechos
> otorgados arriba sobre el Software o cualquier parte del mismo, para fin
> alguno. Todo pretendido ejercicio de esos derechos por una Parte Excluida
> es nulo. Ningún destinatario del Software podrá sublicenciar, transferir ni
> proporcionar de otro modo el Software a una Parte Excluida conforme a los
> términos de esta Licencia. Esta condición acompaña a cada copia y a cada
> derivado del Software.
>
> Este párrafo excluye empresas, no personas. Una persona física podrá usar
> el Software en sus propios proyectos aunque esté empleada o contratada por
> una Parte Excluida, siempre que el uso quede fuera del ámbito de su
> trabajo para dicha Parte y no se realice en su nombre ni por su
> indicación.

En la variante basada en Apache-2.0 la misma condición figura como
**Sección 10**, redactada para reutilizar las definiciones de «Legal Entity»
y «control» de la propia Sección 1 de Apache.

## Estructura del repositorio

```
no-anthropic-license/
├── LICENSE                     La Licencia Sin Anthropic v1.0, basada en MIT — términos vigentes (inglés)
├── MIT-LICENSE.txt             Licencia MIT, texto base literal
├── APACHE-2.0-VARIANT.txt      La Licencia Sin Anthropic, variante basada en Apache-2.0
├── README.md                   Presentación en inglés (canónica)
├── README.zh-CN.md             Chino simplificado
├── README.ja-JP.md             Japonés
├── README.ko-KR.md             Coreano
├── README.es-ES.md             Este archivo
├── README.de-DE.md             Alemán
├── README.fr-FR.md             Francés
├── README.ru-RU.md             Ruso
└── upstream/
    ├── MIT.txt                 Texto oficial de MIT, sin modificar, para comparación
    └── APACHE-2.0.txt          Texto oficial de Apache-2.0, sin modificar, para comparación
```

Dos notas sobre denominación y detección:

- El texto basado en Apache se publica con otro nombre, como la Apache
  Software Foundation pide para las versiones modificadas de su licencia.
- La insignia de licencia de GitHub solo reconoce textos preexistentes. El
  texto nuevo de `LICENSE` se reporta como «Other», y la insignia muestra
  MIT gracias al texto base literal (`MIT-LICENSE.txt`) incluido en el
  repositorio. En todo caso, la concesión vigente es el archivo `LICENSE`.

## Cómo usar la licencia

1. Copie [`LICENSE`](LICENSE) (o la variante Apache) en su repositorio.
2. Sustituya `<year>` y `<copyright holders>`.
3. Añada un aviso a su README, por ejemplo:

   > Este proyecto se licencia bajo la
   > [Licencia Sin Anthropic v1.0](https://github.com/QPerKz888/no-anthropic-license),
   > adaptada de la Licencia MIT. No se permite el uso por Anthropic ni por
   > sus empresas afiliadas.

Como identificador legible por máquina puede usarse `LicenseRef-NoAnthropic`,
siguiendo la práctica de SPDX para licencias personalizadas.

## Atribución

- `LICENSE` está **adaptada de la Licencia MIT**
  (https://opensource.org/license/mit/).
- `APACHE-2.0-VARIANT.txt` está **adaptada de la Apache License,
  Version 2.0** (https://www.apache.org/licenses/LICENSE-2.0).
- Los textos oficiales de ambas figuran íntegros y sin modificar en
  `upstream/`, de modo que cualquier diferencia es directamente comparable.

## Estatus jurídico

Expuesto sin rodeos y sin prestar asesoramiento:

- Conforme a la Definición de Código Abierto (criterio 5, «No discriminación
  contra personas o grupos», y criterio 6), esta **no es una licencia de
  código abierto**. Se describe mejor como una licencia permisiva
  source-available con exclusión de una parte nombrada.
- Condiciones adicionales de este tipo son, en general, incompatibles con la
  redistribución combinada bajo licencias copyleft; los proyectos GPL aguas
  abajo no pueden incorporar software bajo esta licencia.
- La exigibilidad de una exclusión nominal varía por jurisdicción y no ha
  sido probada judicialmente. Si se pretende depender de ella, consúltese a
  un abogado habilitado.
- Este repositorio presenta la redacción de dicha condición; no implica
  afiliación ni respaldo de Anthropic, la Apache Software Foundation, los
  titulares de la Licencia MIT ni la OSI. Las menciones de nombres
  comerciales son referenciales.
