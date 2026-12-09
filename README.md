## Résumé en français

Ce tableau de bord Power BI s’appuie sur le recensement 2020 de l’INEGI pour comparer les 32 entités fédérées du Mexique. Il présente des indicateurs de population et de logement, ainsi qu’une analyse régionale des personnes qui parlent une langue autochtone.

J’ai créé les mesures en DAX et vérifié les résultats à partir des tableaux officiels. Par exemple, j’ai confirmé que l’écart de 273 386 personnes entre la somme des groupes d’âge et le total national correspond aux personnes dont l’âge n’est pas renseigné.

[Consulter le tableau de bord (PDF, en espagnol)](INEGI.pdf) · [Voir les contrôles de validation](validacion.md)

## English summary

This Power BI dashboard uses Mexico’s 2020 INEGI census to compare the country’s 32 federal entities. It covers population and housing and shows how the share of people who speak an Indigenous language varies by region.

I built the DAX measures and checked the results against the official census tables. For example, I confirmed that the 273,386-person gap between the sum of the age groups and the national total came from records where age was not reported.

[View the dashboard (PDF, in Spanish)](INEGI.pdf) · [See the validation checks](validacion.md)

# México 2020 — Población y vivienda en Power BI

Tablero interactivo para comparar indicadores de población y vivienda entre las entidades federativas de México a partir del Censo 2020 de INEGI.

<img width="1325" height="763" alt="INEGI_01-poblacion-vivienda" src="https://github.com/user-attachments/assets/a6d874ed-ab29-415f-bd57-c6df6f71f1a9" />


[Ver el reporte en PDF](INEGI.pdf) · [Abrir el archivo de Power BI](INEGI.pbix) · [Consultar la validación](validacion.md)

## Preguntas del análisis

- ¿En qué entidades se concentra la población?
- ¿Cómo cambia la comparación al agrupar las entidades por región?
- ¿Cómo se distribuye la población de 3 años y más que habla una lengua indígena?

## Resultados

- El censo registró 126 014 024 habitantes a nivel nacional.
- El Estado de México fue la entidad más poblada, con 16 992 418 habitantes.
  Colima registró 731 391 habitantes.

## Páginas del reporte

1. **Población y vivienda.** Comparación de población y viviendas totales
   por entidad, con mapa, ranking y filtro.
2. **Comparación regional.** Población, vivienda, grupos de edad
   y relación de hombres por cada 100 mujeres.
3. **Lengua indígena.** Comparación de personas hablantes de 3 años y más
   por región y sexo.

## Modelo y metodología

La tabla censal `INE_ENTIDAD_2020` contiene los indicadores por entidad.
La tabla `REGIONES` identifica la agrupación regional utilizada en el tablero.
Las medidas DAX calculan los totales y la relación hombres-mujeres según
el filtro seleccionado.

El análisis corresponde al Censo 2020 y describe ese momento censal.
Las comparaciones son descriptivas.

## Fuente

[INEGI — Censo de Población y Vivienda 2020](https://www.inegi.org.mx/programas/ccpv/2020/)
