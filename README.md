# Actividad de aprendizaje: SQL

## Instrucciones:

Considerando el desorden financiero que lo tiene aparentemente al borde
de la ruina y haciendo gala de su nueva habilidad con SQL, ha decidido
ordenar la información en una base de datos con el fin de sacar ciertas
conclusiones. Para ello ha dispuesto la información ordenada en cuotas
mensuales. 

Se considera la siguiente tabla (actividad4.sql):

![Tabla inicial de finanzas personales](img/00-tabla-inicial.png)

![Tabla creada en pgAdmin](img/01-tabla-creada.png)


## Preguntas con respuesta y pantallazos de evidencia

### Se creó una consulta SQL para averiguar:

1. A quién(es) le debe más dinero y cuánto: 

Vicios varios por 35.000.

![A quién(es) le debe más dinero y cuánto](img/03-max-deuda.png)

2. Quién(es) le debe más dinero a ud. y cuánto: 

Compañero trabajo por 50.000.

![Quién(es) le debe más dinero a ud. y cuánto](img/05-max-me-debe.png)

3. Cuánto dinero debe en total: 

Se debe 75.000.

![Cuánto dinero debe en total](img/06-deuda-total.png)

4. Cuánto dinero debe en promedio: 

En promedio 12.500.

![Cuánto dinero debe en promedio](img/07-deuda-promedio.png)

5. Suponiendo que no puede pagar más de una cuota al mes. ¿Cuántos
meses demoraría en saldar su deuda?: 

Se demoraria 42 meses.

![¿Cuántos meses demoraría en saldar su deuda?](img/08-meses-deuda.png)

6. Suponga que logar cobrar todo lo que le deben en un mismo día y
decide usar todo eso para pagar lo que se pueda de su deuda:

- ¿A cuánto ascendería su nueva deuda reducida? 

La nueva deuda de 15.000

![¿A cuánto ascendería su nueva deuda reducida?](img/09-nueva-deuda.png)

- ¿Cuánto tendría que pagar mensualmente para pagar todo lo
que resta en las cuotas ya acordadas? 

Cuota mensual: $357,14

![¿Cuánto tendría que pagar mensualmente para pagar todo lo que resta en las cuotas ya acordadas?](img/10-valor-cuota.png)

7. Repentinamente recibes una llamada telefónica. Es tu pareja, y parece
que tiene un problema. Te explica de varias formas una misma situación
como intentando que reacciones de alguna forma, como si supieras algo
que no quieres decir, cuando de pronto lo recuerdas: LE DEBES 50 LUCAS Y
NO TE ACORDABAS. 

Insertar un nuevo registro en la tabla de 50.000 en 1 cuota de pareja

![Nueva registro en la tabla](img/11-nuevo-registro.png)

![Nuevo registro en la tabla](img/12-nuevo-registro.png)

8. Con este cambio empezó a temblar realmente tu situación
económica y lo primero que quisiera averiguar es ¿De cuánto será la
cuota a pagar este mes?

Será de 74.500

![Nueva cuota a pagar](img/14-cuota-mes.png)

9. No tuviste la valentía para negociar las cuotas con tu pareja, pero la señora
del almacén de la esquina te tiene buena y te permitió bondadosamente
pagarle en 13 cuotas.

Realizar el update en la tabla de 13 cuotas en almacén

![Nueva cuota a pagar](img/15-cuota-almacen.png)

![Nueva cuota a pagar](img/16-cuota-almacen.png)

10. Ahora que realizaste este pequeño (pero importante) ajuste ¿De
cuánto será la cuota a pagar este mes? 

La cuota será de 69.000

![Cuota a pagar este mes](img/17-nueva-cuota.png)


## Archivos

- `actividad4.sql` - El script SQL completo
- `README.md` - Este archivo
- Carpeta `img/` - Las capturas de pantalla de los resultados


## Autor

Patricio Valenzuela Henriquez


## Repositorio GitHub

https://github.com/PATRICIORVH/modulo-05-02 