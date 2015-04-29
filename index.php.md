<!DOCTYPE html>
<html lang="es">
<head>
<title>Catálogo | Dinamex</title>
<meta charset="utf-8">
<script type="text/javascript" src="http://code.jquery.com/jquery-1.11.1.min.js"></script>
<script type="text/javascript" src="procesar.js"></script>
<?php
include("configuracion.inc.php");
$link=conectar($bd_host,$bd_usuario,$bd_pwd,$bd_nombre);
mysql_query('SET NAMES \'utf8\'');
$c=mysql_query("select * from tabla_anos",$link);
?>
<style>

</style>
</head>
<body>
<div class="span5 offset1">
<form class="form-horizontal" id="formdependiente">
<div class="control-group">
<label class="control-label" for="ano">Año</label>
<div class="controls">
<select name="ano" class="selectdepend" id="ano">
<option value="">-Seleccionar año-</option>
<?php while($r= mysql_fetch_object($c)){
echo "<option value=".$r->id.">".$r->name."</option>";
} ?>
</select>
</div>
</div>
<div class="control-group">
<label class="control-label" for="marca">Marca</label>
<div class="controls">
<select name="marca" class="selectdepend" id="marca" disabled="disabled">
<option value="">-Seleccionar marca-</option>
</select>
</div>
</div>
<div class="control-group">
<label class="control-label" for="modelo">Modelo</label>
<div class="controls">
<select name="modelo" class="selectdepend" id="modelo" disabled="disabled">
<option value="">-Seleccioner modelo-</option>
</select>
</div>
</div>

<div class="control-group">
<label class="control-label" for="motor">Motor</label>
<div class="controls">
<select name="motor" class="selectdepend" id="motor" disabled="disabled">
<option value="">-Seleccioner motor-</option>
</select>
</div>
</div>
</form>
</div>
<ul id="producto"></ul>
</body>
</html>