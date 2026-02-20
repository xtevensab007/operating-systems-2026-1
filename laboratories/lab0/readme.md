# Lab 0 - Sistemas Operativos

## Paso 1: Crear el directorio y navegar
```bash
mkdir -p ~/operating-systems-20261/laboratories/lab0
cd ~/operating-systems-20261/laboratories/lab0
```

## Paso 2: Imprimir ruta absoluta y guardarla
```bash
pwd | tee path.txt
```
`pwd` imprime la ruta actual. `tee` la muestra en pantalla y la escribe en el archivo.

## Paso 3: Crear 4 directorios con un solo comando
```bash
mkdir example music photos projects
```

## Paso 4: Crear 100 archivos en cada directorio
```bash
touch example/file{1..100} music/file{1..100} photos/file{1..100} projects/file{1..100}
```
Se usa la expansión de llaves `{1..100}` de bash.

## Paso 5: Borrar primeros 10 y últimos 20 archivos
```bash
for dir in example music photos projects; do
  rm ${dir}/file{1..10} ${dir}/file{81..100}
done
```

## Paso 6: Mover directorios a projects
```bash
mv example music photos projects/
```

## Paso 7: Eliminar archivos de projects con modo verboso
```bash
find projects -maxdepth 1 -type f -exec rm -v {} \; > output.txt
```
`find` busca solo archivos (`-type f`) en el nivel inmediato. `-v` muestra cada archivo eliminado.

## Shortcuts y tips útiles
- `Tab`: autocompletar rutas y comandos
- `Ctrl + C`: cancelar un comando en ejecución
- `Ctrl + L`: limpiar la terminal
- `!!`: repetir el último comando
- `cd -`: volver al directorio anterior
