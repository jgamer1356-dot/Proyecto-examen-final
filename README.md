<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulario y Galería</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-success-subtle">

<div class="container mt-5">

    <!-- FORMULARIO -->
    <div class="card shadow-lg p-4 mx-auto mb-5" style="max-width: 400px;">

        <h2 class="text-center text-success mb-4">
            🍓🍍 Llena el Siguiente Requisito
        </h2>

        <form onsubmit="return mostrarGaleria()">

            <div class="mb-3">
                <label class="form-label">Ingrese Su Nombre</label>
                <input type="text" class="form-control" placeholder="Ingrese su nombre" required>
            </div>

            <div class="mb-3">
                <label class="form-label">Ingrese Su Grado</label>
                <input type="text" class="form-control" placeholder="Ingrese su grado" required>
            </div>

            <div class="mb-3">
                <label class="form-label">Seleccione Su Sabor</label>
                <select class="form-select" id="sabor">
                    <option value="fresaypina">Fresa y Piña</option>
                </select>
            </div>

            <button type="submit" class="btn btn-success w-100">
                Ver Galería
            </button>

        </form>

    </div>

    <!-- GALERÍA -->
    <div id="galeria" style="display:none;">

        <h2 id="tituloGaleria" class="text-center mb-4 text-success">
            🍓🍍 Fresas y Piñas Seleccionadas
        </h2>

        <div class="row g-4">

            <div class="col-md-6">
                <div class="card h-100 shadow">
                    <img src="imagen1.jpeg" class="card-img-top">
                    <div class="card-body">
                        <h5>Paso 1</h5>
                        <p>Selección de frutas frescas para la preparación.</p>
                    </div>
                </div>
            </div>

            <div class="col-md-6">
                <div class="card h-100 shadow">
                    <img src="imagen2.jpeg" class="card-img-top">
                    <div class="card-body">
                        <h5>Paso 2</h5>
                        <p>Lavado y preparación de las frutas.</p>
                    </div>
                </div>
            </div>

            <div class="col-md-6">
                <div class="card h-100 shadow">
                    <img src="imagen3.jpeg" class="card-img-top">
                    <div class="card-body">
                        <h5>Paso 3</h5>
                        <p>Proceso de cocción y mezcla de ingredientes.</p>
                    </div>
                </div>
            </div>

            <div class="col-md-6">
                <div class="card h-100 shadow">
                    <img src="imagen4.jpeg" class="card-img-top">
                    <div class="card-body">
                        <h5>Paso 4: Envasado</h5>
                        <p>La preparación terminada se envasa y queda lista para disfrutar.</p>
                    </div>
                </div>
            </div>

            <div class="col-md-6">
                <div class="card h-100 shadow">
                    <img src="imagen5.jpeg" class="card-img-top">
                    <div class="card-body">
                        <h5>Paso 5</h5>
                        <p>Se revisa la calidad del producto antes de su presentación final.</p>
                    </div>
                </div>
            </div>

            <div class="col-md-6">
                <div class="card h-100 shadow">
                    <img src="imagen6.jpeg" class="card-img-top">
                    <div class="card-body">
                        <h5>Paso 6</h5>
                        <p>Decoración y preparación para su consumo.</p>
                    </div>
                </div>
            </div>

            <div class="col-md-6 mx-auto">
                <div class="card h-100 shadow">
                    <img src="imagen7.jpeg" class="card-img-top">
                    <div class="card-body">
                        <h5>Paso 7: Producto Final</h5>
                        <p>Fresas y piñas listas para disfrutar y compartir.</p>
                    </div>
                </div>
            </div>

        </div>

    </div>

</div>

<script>
function mostrarGaleria() {

    let sabor = document.getElementById("sabor").value;
    let titulo = document.getElementById("tituloGaleria");

    if (sabor === "fresaypina") {
        titulo.innerHTML = "🍓🍍 Fresas y Piñas Seleccionadas";
    }

    document.getElementById("galeria").style.display = "block";

    return false;
}
</script>

</body>
</html>
