# Entregas, bugs e incidencias

Cuando surge un problema, separa siempre tres estados: investigar, corregir y
desplegar. No son equivalentes. Esta distinción evita comunicar más de lo que
sabes.

## Investigar y reproducir

> **ふぐあい を さいげん できます か。**<br>
> *fuguai o saigen dekimasu ka?*<br>
> ¿Se puede reproducir el bug?
> English: Can the bug be reproduced?

> **はい、さいげん できます。**<br>
> *hai, saigen dekimasu.*<br>
> Sí, se puede reproducir.
> English: Yes, it can be reproduced.

> **げんいん は わかりました か。**<br>
> *gen'in wa wakarimashita ka?*<br>
> ¿Ya se conoce la causa?
> English: Do we know the cause yet?

> **まだ わかりません。ちょうさ しています。**<br>
> *mada wakarimasen. chousa shite imasu.*<br>
> Aún no lo sé. Estoy investigando.
> English: Not yet. I am investigating it.

## Corregir, probar y desplegar

> **しゅうせい しました か。**<br>
> *shuusei shimashita ka?*<br>
> ¿Ya lo has corregido?
> English: Have you fixed it yet?

> **はい、しゅうせい しました。いま テスト しています。**<br>
> *hai, shuusei shimashita. ima tesuto shite imasu.*<br>
> Sí, lo he corregido. Ahora estoy probándolo.
> English: Yes, I have fixed it. I am testing it now.

> **リリース は いつ です か。**<br>
> *ririisu wa itsu desu ka?*<br>
> ¿Cuándo es el release?
> English: When is the release?

> **あした の よてい です。**<br>
> *ashita no yotei desu.*<br>
> Está previsto para mañana.
> English: It is scheduled for tomorrow.

`しゅうせい しました` (*shuusei shimashita*) indica que aplicaste una
corrección. No afirma por sí solo que pasó todas las pruebas ni que está en
producción. Para eso, comunica también el estado de `テスト` (*tesuto*, prueba)
y `リリース` (*ririisu*, release).

## Atender una incidencia sin prometer demasiado

> **この しょうがい に たいおう できます か。**<br>
> *kono shougai ni taiou dekimasu ka?*<br>
> ¿Puedes hacerte cargo de esta incidencia?
> English: Can you handle this incident?

> **はい、たいおうします。**<br>
> *hai, taiou shimasu.*<br>
> Sí, me haré cargo / actuaré sobre ello.
> English: Yes, I will handle it.

> **もんだい は あります か。**<br>
> *mondai wa arimasu ka?*<br>
> ¿Hay algún problema?
> English: Is there a problem?

> **いま かくにん しています。**<br>
> *ima kakunin shite imasu.*<br>
> Ahora lo estoy comprobando.
> English: I am checking it now.

Con `たいおうします` (*taiou shimasu*, atender / gestionar), `に` (*ni*) marca
el asunto que atiendes. En «¿Hay algún problema?», `は` (*wa*) presenta el
problema como el tema de la pregunta.

| Japonés | Romaji | Español | English |
|---|---|---|---|
| テスト で ふぐあい が みつかりました。 | tesuto de fuguai ga mitsukarimashita. | Se detectó un fallo durante las pruebas. | A bug was found during testing. |
| いま、げんいん を ちょうさ しています。 | ima, gen'in o chousa shite imasu. | Ahora estamos investigando la causa. | We're investigating the cause now. |
| この ふぐあい に たいおうします。 | kono fuguai ni taiou shimasu. | Me haré cargo de este fallo. | I'll handle this bug. |

`で` (*de*) sitúa el hallazgo en las pruebas y `が` (*ga*) marca qué se
encontró. `を` (*o*) marca qué investigas: la causa.

`たいおうします` (*taiou shimasu*) promete que atenderás el asunto, no que ya
esté solucionado. Tras actuar, di qué hiciste y qué falta: investigar,
corregir, probar o desplegar.

## Secuencia mental mínima

| Estado | Japonés | Romaji | Mensaje honesto | English |
|---|---|---|---|---|
| investigar | 調査中（ちょうさちゅう） | chousa-chuu | todavía investigo | investigating |
| corregido | 修正済み（しゅうせいずみ） | shuusei-zumi | cambio aplicado | fixed |
| probado | テスト済み（テストずみ） | tesuto-zumi | prueba completada | tested |
| desplegado | リリース済み（リリースずみ） | ririisu-zumi | release realizado | released / deployed |

| Japonés | Romaji | Español | English |
|---|---|---|---|
| げんいん は ちょうさちゅう です。 | gen'in wa chousa-chuu desu. | La causa está en investigación. | The cause is under investigation. |
| この ふぐあい は しゅうせいずみ です。 | kono fuguai wa shuusei-zumi desu. | Este fallo ya está corregido. | This bug has been fixed. |

`は` (*wa*) indica de qué das el estado. `中（ちゅう）` (*chuu*) indica que el
trabajo sigue en curso. `済み（ずみ）` (*zumi*) indica que ese paso ya se completó.

Regla práctica: usa el estado más preciso que puedas defender. Es mejor decir
“investigando” que afirmar “sin problema” antes de verificarlo.
