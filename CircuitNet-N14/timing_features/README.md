# Decompress

## Concatenate split files
```
cat nvdla-large-part* > nvdla-large.tar.gz
cat RISCY-FPU-part* > RISCY-FPU.tar.gz
cat RISCY-part* > RISCY.tar.gz
cat zero-riscy-part* > zero-riscy.tar.gz
```

## Decompress *tar.gz files
```
tar -zxvf [design name].tar.gz
```
