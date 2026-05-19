# DIT_REQUIREMENT_TO_INSTALL_SPARK
# Complete Spark Installation Guide (Windows)

---

## 1. Requirements

### Java (mandatory)

Install Java 17 (recommended):

```powershell
winget install EclipseAdoptium.Temurin.17.JDK
```

Verify:

```powershell
java -version
```

---

### Optional Tools (recommended for Data Engineering)

```powershell
winget install Scala.Scala.2
winget install sbt.sbt
```

Verify:

```powershell
scala -version
sbt --version
```

---

## 2. Download Spark

Download Spark 3.5.8:

```powershell
curl -o spark.tgz https://archive.apache.org/dist/spark/spark-3.5.8/spark-3.5.8-bin-hadoop3.tgz
```

---

## 3. Extract Spark

Install 7-Zip if needed: https://www.7-zip.org

Extract (two passes required — .tgz is a compressed tar):

```powershell
& "C:\Program Files\7-Zip\7z.exe" x spark.tgz
```

```powershell
& "C:\Program Files\7-Zip\7z.exe" x spark.tar
```

---

## 4. Move Spark

```powershell
mkdir C:\spark
Move-Item .\spark-3.5.8-bin-hadoop3 C:\spark\
```

Final path:

```
C:\spark\spark-3.5.8-bin-hadoop3
```

---

## 5. Set Environment Variables

### SPARK_HOME

```powershell
setx SPARK_HOME "C:\spark\spark-3.5.8-bin-hadoop3"
```

### PATH

```powershell
setx PATH "%PATH%;C:\spark\spark-3.5.8-bin-hadoop3\bin"
```

### JAVA_HOME check (optional but recommended)

```powershell
echo $env:JAVA_HOME
```

---

## 6. Windows Fix (Important)

Spark requires Hadoop `winutils.exe` to run on Windows.

Create the folder:

```powershell
mkdir C:\hadoop\bin
```

Download `winutils.exe` for Hadoop 3.3.6:

```
https://github.com/cdarlint/winutils/raw/master/hadoop-3.3.6/bin/winutils.exe
```

Place the file here:

```
C:\hadoop\bin\winutils.exe
```

Set environment variables:

```powershell
setx HADOOP_HOME "C:\hadoop"
setx PATH "%PATH%;C:\hadoop\bin"
```

---

## 7. Restart Terminal

Close PowerShell completely and reopen it before continuing.

---

## 8. Test Installation

### Test Spark Shell

```powershell
spark-shell
```

Expected output:

```
scala>
```

### Test Spark Submit

```powershell
spark-submit --version
```

---

## 9. Final Checklist

| Component                | Status |
|--------------------------|--------|
| Java 17                  | OK     |
| Scala 2.12 (recommended) | OK     |
| Spark 3.5.8              | OK     |
| sbt                      | OK     |
| winutils                 | OK     |

---

## Common Issues

**spark-shell not found**
Path not set or terminal not restarted. Re-run `setx` commands and open a new terminal.

**winutils error**
Hadoop folder is missing or `HADOOP_HOME` is not set correctly.

**Java error**
`JAVA_HOME` is pointing to the wrong directory. Verify with `echo $env:JAVA_HOME`.

---

## Result

After completing this guide you will have:

- A working Apache Spark environment on Windows
- A setup ready for Data Engineering workflows
- Compatibility with Kafka, PostgreSQL, and MinIO integrations
- A base ready for IntelliJ IDEA projects
