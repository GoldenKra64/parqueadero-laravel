<h1>Tarea - Desarrollo en Plataformas</h1>

<b>Estudiante:</b> Francisco Miguez<br>
<b>Fecha:</b> 2025-12-16<br>
<b>Paralelo:</b> 3<br>

<hr>
<h3>Mis Decisiones de Diseño</h3>
<b>Nombre de la tabla:</b> Vehiculo

<table>
    <thead>
        <th>Campo</th>
        <th>Tipo</th>
        <th>¿Obligatorio?</th>
    </thead>
    <tbody>
        <tr>
            <td>id</td>
            <td>int</td>
            <td>si</td>
        </tr>
        <tr>
            <td>placa</td>
            <td>char</td>
            <td>si</td>
        </tr>
        <tr>
            <td>tipo</td>
            <td>char</td>
            <td>si</td>
        </tr>
        <tr>
            <td>propietario</td>
            <td>char</td>
            <td>no</td>
        </tr>
        <tr>
            <td>observaciones</td>
            <td>char</td>
            <td>no</td>
        </tr>
        <tr>
            <td>created_at</td>
            <td>timestamp</td>
            <td>si</td>
        </tr>
        <tr>
            <td>updated_at</td>
            <td>timestamp</td>
            <td>si</td>
        </tr>
        <tr>
            <td>estado</td>
            <td>char</td>
            <td>si</td>
        </tr>
    </tbody>
</table>

<b>Tipos de vehículo</b><br>
<ul>
    <li>Automóvil</li>
    <li>Motocicleta</li>
    <li>Camión</li>
    <li>Otros</li>
</ul>

<b>¿Se puede eliminar registros?</b><br>
No se eliminaran los automóviles. Sin embargo, se optará por un borrado lógico, cambiando el estado
del automóvil a INA, evitando mostrarlo en la lista principal

<b>Razón:</b> La razón principal para optar por un borrado lógico es que de esa forma
podemos tener un registro de los automóviles que aparcaron en ParkingExpress

<hr>
