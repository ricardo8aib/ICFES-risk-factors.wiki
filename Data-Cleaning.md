## Data

The students' results and their socioeconomic factors recollected by ICFES from 2019 to 2020 will be used for this project.
Below are the sources for both datasets used:
1. Results 2019: https://www.datos.gov.co/Educaci-n/Saber-11-2019-2/ynam-yc42
2. Results 2020: https://www.datos.gov.co/Educaci-n/Saber-11-2020-2/rnvb-vnyh

The following is a dictionary for the fields in the datasets:



1. **ESTU_TIPODOCUMENTO**: Student's ID type.     
2. **ESTU_NACIONALIDAD**: Student's nattionality.
3. **ESTU_GENERO**: Student's gender.
4. **ESTU_FECHANACIMIENTO**: Student's birth date .
5. **PERIODO**: Examn's application period.
6. **ESTU_CONSECUTIVO**: No info was found about this field.
7. **ESTU_ESTUDIANTE**: Type of student.
8. **ESTU_TIENEETNIA**: Flag that indicates if the student is part of an Ethnic group.
9. **ESTU_ETNIA**: Student's ethnic group.
10. **ESTU_PAIS_RESIDE**: Student's recidence country.
11. **ESTU_DEPTO_RESIDE**: Student's residence region.             
12. **ESTU_COD_RESIDE_DEPTO**: Student's residence region's code.        
13. **ESTU_MCPIO_RESIDE**: Student's city of residence.            
14. **ESTU_COD_RESIDE_MCPIO**: Student's city of residence code.    
15. **FAMI_ESTRATOVIVIENDA**: Student's neighborhood type       
16. **FAMI_PERSONASHOGAR**: Number of people living at the student's home.
17. **FAMI_CUARTOSHOGAR**: Number of rooms in the student's home.        
18. **FAMI_EDUCACIONPADRE**: Edutcation level for student's dad.        
19. **FAMI_EDUCACIONMADRE**: Edutcation level for student's mom.           
20. **FAMI_TRABAJOLABORPADRE**: Student's father's occupation.      
21. **FAMI_TRABAJOLABORMADRE**: Student's mother's occupation.        
22. **FAMI_TIENEINTERNET**: Flag that indicates if the student's home has internet access.       
23. **FAMI_TIENESERVICIOTV**: Flag that indicates if the student's home has cable TV.          
24. **FAMI_TIENECOMPUTADOR**: Flag that indicates if the student's home has a computer.               
25. **FAMI_TIENELAVADORA**: Flag that indicates if the student's home has a washing machine.            
26. **FAMI_TIENEHORNOMICROOGAS**: Flag that indicates if the student's home has a microwave.      
27. **FAMI_TIENEAUTOMOVIL**: Flag that indicates if the student's home has a car.          
28. **FAMI_TIENEMOTOCICLETA**: Flag that indicates if the student's home has a motorcycle.         
29. **FAMI_TIENECONSOLAVIDEOJUEGOS**: Flag that indicates if the student's home has a video games console.   
30. **FAMI_NUMLIBROS**: Number of books at student's home.               
31. **FAMI_COMELECHEDERIVADOS:** Flag that indicates if the student eats dairy products.
32. **FAMI_COMECARNEPESCADOHUEVO:** Flag that indicates if the student eats meat, chicken, pork, and/or eggs.    
33. **FAMI_COMECEREALFRUTOSLEGUMBRE:** Flag that indicates if the student eats fruits and/or cereals. 
34. **FAMI_SITUACIONECONOMICA:** Indicates if the economy of the family has improved during the current year.      
35. **ESTU_DEDICACIONLECTURADIARIA:** Student's daily reading hours.
36. **ESTU_DEDICACIONINTERNET:** Student's daily internet hours.      
37. **ESTU_HORASSEMANATRABAJA:** Student's weekly working hours.
38. **ESTU_TIPOREMUNERACION:** A flag that indicates if the student earns cash.        
39. **COLE_CODIGO_ICFES:** School's ICFES code.        
40. **COLE_COD_DANE_ESTABLECIMIENTO:** School's DANE code.
41. **COLE_NOMBRE_ESTABLECIMIENTO:** School's name.
42. **COLE_GENERO:** Gender of the school's students.                
43. **COLE_NATURALEZA:** A flag that indicates if the school is public or private.
44. **COLE_CALENDARIO:** Academic calendar type of the school.
45. **COLE_BILINGUE:** A flag that indicates if the school is bilingual.
46. **COLE_CARACTER:** Academic focus of the school.
47. **COLE_COD_DANE_SEDE:** School's DANE location code
48. **COLE_NOMBRE_SEDE:** School's local name
49. **COLE_SEDE_PRINCIPAL:** School's main name
50. **COLE_AREA_UBICACION:** Location flag
51. **COLE_JORNADA:** School's work hours type
52. **COLE_COD_MCPIO_UBICACION:**  School's city code   
53. **COLE_MCPIO_UBICACION:** School's city name 
54. **COLE_COD_DEPTO_UBICACION:** School's state code
55. **COLE_DEPTO_UBICACION:** School's state name  
56. **ESTU_PRIVADO_LIBERTAD:** Flag that indicates if the student is in jail
57. **ESTU_COD_MCPIO_PRESENTACION:** The city code in which the student presented the test
58. **ESTU_MCPIO_PRESENTACION:** The city in which the student presented the test
59. **ESTU_DEPTO_PRESENTACION:** The state in which the student presented the test   
60. **ESTU_COD_DEPTO_PRESENTACION:** The state code in which the student presented the test
61. **PUNT_LECTURA_CRITICA:** Student's reading test score
62. **PERCENTIL_LECTURA_CRITICA:** Student's reading test score percentile 
63. **DESEMP_LECTURA_CRITICA:**  Student's reading test performance  
64. **PUNT_MATEMATICAS:** Student's math test score    
65. **PERCENTIL_MATEMATICAS:** Student's math test score percentile      
66. **DESEMP_MATEMATICAS:** Student's math test performance     
67. **PUNT_C_NATURALES:**  Student's biology test score       
68. **PERCENTIL_C_NATURALES:** Student's biology test score percentile      
69. **DESEMP_C_NATURALES:**  Student's biology test performance    
70. **PUNT_SOCIALES_CIUDADANAS:**  Student's social studies test score
71. **PERCENTIL_SOCIALES_CIUDADANAS:** Student's social studies test score percentile 
72. **DESEMP_SOCIALES_CIUDADANAS:** Student's social studies test performance
73. **PUNT_INGLES:** Student's english test score
74. **PERCENTIL_INGLES:** Student's english test score percentile         
75. **DESEMP_INGLES:** Student's english test performance         
76. **PUNT_GLOBAL:**  Student's general score             
77. **PERCENTIL_GLOBAL:**  Student's percentile             
78. **ESTU_INSE_INDIVIDUAL:** No info was found about this field.      
79. **ESTU_NSE_INDIVIDUAL:** No info was found about this field.
80. **ESTU_NSE_ESTABLECIMIENTO:** No info was found about this field.
81. **ESTU_ESTADOINVESTIGACION:** No info was found about this field.
82. **ESTU_GENERACION-E:** No info was found about this field.

### Load and explore the data


```python
# Import libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from datetime import datetime
import warnings
pd.set_option('display.max_columns', None)
warnings.filterwarnings('ignore')

# Load the data files
data_2019 = pd.read_csv("../data/Saber_11__2019-2.csv")
data_2020 = pd.read_csv("../data/Saber_11__2020-2.csv")

# Check consistency between dataframe´s columns
print(data_2019.shape)
print(data_2020.shape)
```

    (546212, 82)
    (504872, 81)
    

Since data_2019 has an additional column, it's necessary to drop that extra column


```python
# Get a list for each of the columns
columns_2019 = data_2019.columns
columns_2020 = data_2020.columns

# Get the common columns among both lists
common_columns = [column for column in columns_2019 if column in columns_2020]

# Keep only common columns
data_2019 = data_2019[common_columns]

# Join both dataframes
data = pd.concat([data_2019, data_2020])

# Explore the columns:
data.info()
```

    <class 'pandas.core.frame.DataFrame'>
    Int64Index: 1051084 entries, 0 to 504871
    Data columns (total 81 columns):
     #   Column                         Non-Null Count    Dtype  
    ---  ------                         --------------    -----  
     0   ESTU_TIPODOCUMENTO             1051084 non-null  object 
     1   ESTU_NACIONALIDAD              1051084 non-null  object 
     2   ESTU_GENERO                    1051076 non-null  object 
     3   ESTU_FECHANACIMIENTO           1051084 non-null  object 
     4   PERIODO                        1051084 non-null  int64  
     5   ESTU_CONSECUTIVO               1051084 non-null  object 
     6   ESTU_ESTUDIANTE                1051084 non-null  object 
     7   ESTU_TIENEETNIA                1048091 non-null  object 
     8   ESTU_PAIS_RESIDE               1051084 non-null  object 
     9   ESTU_DEPTO_RESIDE              1050705 non-null  object 
     10  ESTU_COD_RESIDE_DEPTO          1051082 non-null  object 
     11  ESTU_MCPIO_RESIDE              1050705 non-null  object 
     12  ESTU_COD_RESIDE_MCPIO          1051082 non-null  object 
     13  FAMI_ESTRATOVIVIENDA           1034106 non-null  object 
     14  FAMI_PERSONASHOGAR             1027448 non-null  object 
     15  FAMI_CUARTOSHOGAR              1028827 non-null  object 
     16  FAMI_EDUCACIONPADRE            1029802 non-null  object 
     17  FAMI_EDUCACIONMADRE            1016639 non-null  object 
     18  FAMI_TRABAJOLABORPADRE         1023262 non-null  object 
     19  FAMI_TRABAJOLABORMADRE         1026016 non-null  object 
     20  FAMI_TIENEINTERNET             1029082 non-null  object 
     21  FAMI_TIENESERVICIOTV           1013365 non-null  object 
     22  FAMI_TIENECOMPUTADOR           1022705 non-null  object 
     23  FAMI_TIENELAVADORA             1027209 non-null  object 
     24  FAMI_TIENEHORNOMICROOGAS       1025312 non-null  object 
     25  FAMI_TIENEAUTOMOVIL            1025069 non-null  object 
     26  FAMI_TIENEMOTOCICLETA          1025181 non-null  object 
     27  FAMI_TIENECONSOLAVIDEOJUEGOS   1025881 non-null  object 
     28  FAMI_NUMLIBROS                 1028587 non-null  object 
     29  FAMI_COMELECHEDERIVADOS        1015151 non-null  object 
     30  FAMI_COMECARNEPESCADOHUEVO     1026153 non-null  object 
     31  FAMI_COMECEREALFRUTOSLEGUMBRE  1008489 non-null  object 
     32  FAMI_SITUACIONECONOMICA        1026511 non-null  object 
     33  ESTU_DEDICACIONLECTURADIARIA   1035976 non-null  object 
     34  ESTU_DEDICACIONINTERNET        1006160 non-null  object 
     35  ESTU_HORASSEMANATRABAJA        1033719 non-null  object 
     36  ESTU_TIPOREMUNERACION          1017930 non-null  object 
     37  COLE_CODIGO_ICFES              1051084 non-null  int64  
     38  COLE_COD_DANE_ESTABLECIMIENTO  1051084 non-null  int64  
     39  COLE_NOMBRE_ESTABLECIMIENTO    1051084 non-null  object 
     40  COLE_GENERO                    1051084 non-null  object 
     41  COLE_NATURALEZA                1051084 non-null  object 
     42  COLE_CALENDARIO                1051084 non-null  object 
     43  COLE_BILINGUE                  968077 non-null   object 
     44  COLE_CARACTER                  1023159 non-null  object 
     45  COLE_COD_DANE_SEDE             1051084 non-null  int64  
     46  COLE_NOMBRE_SEDE               1051084 non-null  object 
     47  COLE_SEDE_PRINCIPAL            1051084 non-null  object 
     48  COLE_AREA_UBICACION            1051084 non-null  object 
     49  COLE_JORNADA                   1051084 non-null  object 
     50  COLE_COD_MCPIO_UBICACION       1051084 non-null  int64  
     51  COLE_MCPIO_UBICACION           1051084 non-null  object 
     52  COLE_COD_DEPTO_UBICACION       1051084 non-null  int64  
     53  COLE_DEPTO_UBICACION           1051084 non-null  object 
     54  ESTU_PRIVADO_LIBERTAD          1051084 non-null  object 
     55  ESTU_COD_MCPIO_PRESENTACION    1050876 non-null  float64
     56  ESTU_MCPIO_PRESENTACION        1050876 non-null  object 
     57  ESTU_DEPTO_PRESENTACION        1050876 non-null  object 
     58  ESTU_COD_DEPTO_PRESENTACION    1050876 non-null  float64
     59  PUNT_LECTURA_CRITICA           1051084 non-null  int64  
     60  PERCENTIL_LECTURA_CRITICA      1051084 non-null  int64  
     61  DESEMP_LECTURA_CRITICA         1051084 non-null  int64  
     62  PUNT_MATEMATICAS               1051084 non-null  int64  
     63  PERCENTIL_MATEMATICAS          1051084 non-null  int64  
     64  DESEMP_MATEMATICAS             1051084 non-null  int64  
     65  PUNT_C_NATURALES               1051084 non-null  int64  
     66  PERCENTIL_C_NATURALES          1051084 non-null  int64  
     67  DESEMP_C_NATURALES             1051084 non-null  int64  
     68  PUNT_SOCIALES_CIUDADANAS       1051084 non-null  int64  
     69  PERCENTIL_SOCIALES_CIUDADANAS  1051084 non-null  int64  
     70  DESEMP_SOCIALES_CIUDADANAS     1051084 non-null  int64  
     71  PUNT_INGLES                    1050731 non-null  float64
     72  PERCENTIL_INGLES               1051084 non-null  int64  
     73  DESEMP_INGLES                  1051084 non-null  object 
     74  PUNT_GLOBAL                    1051084 non-null  int64  
     75  PERCENTIL_GLOBAL               1051084 non-null  object 
     76  ESTU_INSE_INDIVIDUAL           1037135 non-null  object 
     77  ESTU_NSE_INDIVIDUAL            1020098 non-null  object 
     78  ESTU_NSE_ESTABLECIMIENTO       1050991 non-null  float64
     79  ESTU_ESTADOINVESTIGACION       1051084 non-null  object 
     80  ESTU_GENERACION-E              1051084 non-null  object 
    dtypes: float64(4), int64(20), object(57)
    memory usage: 657.6+ MB
    

### Filter by students located in  Atlantico region
Since this project aims to detect risk factors to students located in the Atlantico region, the dataset will be reduced to these population.


```python
data = data[data["COLE_DEPTO_UBICACION"] == "ATLANTICO"]
data.shape
```




    (60843, 81)



### Keep relevant columns
Not all the 81 columns can bring useful information. Only the most relevant will remain.


```python
# Create a new column with the age of students
birth_year = [datetime.strptime(i, "%m/%d/%Y %I:%M:%S %p" ).year for i in data["ESTU_FECHANACIMIENTO"]]
icfes_year = [datetime.strptime(str(i), "%Y%d").year for i in data["PERIODO"]]
age = [icfes-birth for icfes,birth in zip(icfes_year, birth_year)]
data["EDAD"] = age


# Filter by relevant columns
relevant_columns = ["ESTU_GENERO", "EDAD", "COLE_NATURALEZA", "COLE_CARACTER",\
"COLE_AREA_UBICACION", "COLE_MCPIO_UBICACION", "COLE_NOMBRE_ESTABLECIMIENTO", "FAMI_ESTRATOVIVIENDA",\
"FAMI_TIENEINTERNET", "FAMI_TIENECOMPUTADOR", "ESTU_DEDICACIONLECTURADIARIA",\
"ESTU_HORASSEMANATRABAJA","PUNT_LECTURA_CRITICA",\
"DESEMP_LECTURA_CRITICA", "PUNT_MATEMATICAS", "DESEMP_MATEMATICAS", \
"PUNT_C_NATURALES", "DESEMP_C_NATURALES", "PUNT_SOCIALES_CIUDADANAS",\
"DESEMP_SOCIALES_CIUDADANAS","PUNT_INGLES", "PUNT_GLOBAL"]

data_lite = data[relevant_columns].copy()
```

### Handling outliers on the "Age" column


```python
# Explore ande remove outliers on the "AGE" column
print("Max age:", data_lite["EDAD"].max())
print("Min age:", data_lite["EDAD"].min())
print("")

credible_ages = [i for i in data_lite["EDAD"] if 13<i<80]
avg_ages = round(np.mean(credible_ages))
print("AVG(age):", avg_ages)
print("")

# Replace ages avobe 80 years old
data_lite["EDAD"].values[data_lite["EDAD"] > 80] = avg_ages
print("New max age:", data_lite["EDAD"].max())

# Replace ages below 13 years old
data_lite["EDAD"].values[data_lite["EDAD"] < 13] = avg_ages
print("New min age:", data_lite["EDAD"].min())
```

    Max age: 72
    Min age: 13
    
    AVG(age): 17
    
    New max age: 72
    New min age: 13
    

### Explore categorical columns


```python
cat_columns = ["ESTU_GENERO", "FAMI_TIENEINTERNET", "COLE_NATURALEZA",\
               "COLE_CARACTER", "COLE_AREA_UBICACION", "FAMI_ESTRATOVIVIENDA","FAMI_TIENEINTERNET",\
               "FAMI_TIENECOMPUTADOR", "ESTU_DEDICACIONLECTURADIARIA","ESTU_HORASSEMANATRABAJA"]

for column in cat_columns:
    display(pd.DataFrame(data_lite[column].value_counts()))
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ESTU_GENERO</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>F</th>
      <td>32282</td>
    </tr>
    <tr>
      <th>M</th>
      <td>28549</td>
    </tr>
    <tr>
      <th>-</th>
      <td>12</td>
    </tr>
  </tbody>
</table>
</div>



<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>FAMI_TIENEINTERNET</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Si</th>
      <td>37107</td>
    </tr>
    <tr>
      <th>No</th>
      <td>21038</td>
    </tr>
    <tr>
      <th>-</th>
      <td>1419</td>
    </tr>
  </tbody>
</table>
</div>



<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>COLE_NATURALEZA</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>OFICIAL</th>
      <td>44017</td>
    </tr>
    <tr>
      <th>NO OFICIAL</th>
      <td>16826</td>
    </tr>
  </tbody>
</table>
</div>



<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>COLE_CARACTER</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>ACADÉMICO</th>
      <td>31325</td>
    </tr>
    <tr>
      <th>TÉCNICO/ACADÉMICO</th>
      <td>13227</td>
    </tr>
    <tr>
      <th>TÉCNICO</th>
      <td>13200</td>
    </tr>
    <tr>
      <th>NO APLICA</th>
      <td>844</td>
    </tr>
    <tr>
      <th>-</th>
      <td>16</td>
    </tr>
  </tbody>
</table>
</div>



<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>COLE_AREA_UBICACION</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>URBANO</th>
      <td>58525</td>
    </tr>
    <tr>
      <th>RURAL</th>
      <td>2318</td>
    </tr>
  </tbody>
</table>
</div>



<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>FAMI_ESTRATOVIVIENDA</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Estrato 1</th>
      <td>23083</td>
    </tr>
    <tr>
      <th>Estrato 2</th>
      <td>18796</td>
    </tr>
    <tr>
      <th>Estrato 3</th>
      <td>10108</td>
    </tr>
    <tr>
      <th>Estrato 4</th>
      <td>2820</td>
    </tr>
    <tr>
      <th>-</th>
      <td>2198</td>
    </tr>
    <tr>
      <th>Sin Estrato</th>
      <td>1581</td>
    </tr>
    <tr>
      <th>Estrato 5</th>
      <td>828</td>
    </tr>
    <tr>
      <th>Estrato 6</th>
      <td>419</td>
    </tr>
  </tbody>
</table>
</div>



<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>FAMI_TIENEINTERNET</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Si</th>
      <td>37107</td>
    </tr>
    <tr>
      <th>No</th>
      <td>21038</td>
    </tr>
    <tr>
      <th>-</th>
      <td>1419</td>
    </tr>
  </tbody>
</table>
</div>



<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>FAMI_TIENECOMPUTADOR</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Si</th>
      <td>30042</td>
    </tr>
    <tr>
      <th>No</th>
      <td>28463</td>
    </tr>
    <tr>
      <th>-</th>
      <td>631</td>
    </tr>
  </tbody>
</table>
</div>



<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ESTU_DEDICACIONLECTURADIARIA</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>30 minutos o menos</th>
      <td>21022</td>
    </tr>
    <tr>
      <th>Entre 30 y 60 minutos</th>
      <td>16021</td>
    </tr>
    <tr>
      <th>No leo por entretenimiento</th>
      <td>10187</td>
    </tr>
    <tr>
      <th>Entre 1 y 2 horas</th>
      <td>7042</td>
    </tr>
    <tr>
      <th>Más de 2 horas</th>
      <td>3803</td>
    </tr>
    <tr>
      <th>-</th>
      <td>1915</td>
    </tr>
  </tbody>
</table>
</div>



<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ESTU_HORASSEMANATRABAJA</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>43479</td>
    </tr>
    <tr>
      <th>Menos de 10 horas</th>
      <td>8212</td>
    </tr>
    <tr>
      <th>Entre 11 y 20 horas</th>
      <td>3877</td>
    </tr>
    <tr>
      <th>Más de 30 horas</th>
      <td>1599</td>
    </tr>
    <tr>
      <th>Entre 21 y 30 horas</th>
      <td>1376</td>
    </tr>
    <tr>
      <th>-</th>
      <td>1217</td>
    </tr>
  </tbody>
</table>
</div>


Columns with "-" values within the their record will be considered as NaN and handled later in the **Handling missing values** section


```python
for column in cat_columns:
    data_lite[column] = data_lite[column].replace("-", np.nan)
```

### Explore missing values


```python
# Explore missing values
for column in relevant_columns:
    empty_rows_share = data_lite[column].isna().mean()
    
    print("{}% of {} values are missing".format(round(empty_rows_share*100, 2), column))
```

    0.02% of ESTU_GENERO values are missing
    0.0% of EDAD values are missing
    0.0% of COLE_NATURALEZA values are missing
    3.69% of COLE_CARACTER values are missing
    0.0% of COLE_AREA_UBICACION values are missing
    0.0% of COLE_MCPIO_UBICACION values are missing
    0.0% of COLE_NOMBRE_ESTABLECIMIENTO values are missing
    5.27% of FAMI_ESTRATOVIVIENDA values are missing
    4.43% of FAMI_TIENEINTERNET values are missing
    3.84% of FAMI_TIENECOMPUTADOR values are missing
    4.55% of ESTU_DEDICACIONLECTURADIARIA values are missing
    3.78% of ESTU_HORASSEMANATRABAJA values are missing
    0.0% of PUNT_LECTURA_CRITICA values are missing
    0.0% of DESEMP_LECTURA_CRITICA values are missing
    0.0% of PUNT_MATEMATICAS values are missing
    0.0% of DESEMP_MATEMATICAS values are missing
    0.0% of PUNT_C_NATURALES values are missing
    0.0% of DESEMP_C_NATURALES values are missing
    0.0% of PUNT_SOCIALES_CIUDADANAS values are missing
    0.0% of DESEMP_SOCIALES_CIUDADANAS values are missing
    0.0% of PUNT_INGLES values are missing
    0.0% of PUNT_GLOBAL values are missing
    

### Handling missing values

Missing values will be handled as follows:
- Records with missing values on the COLE_CARACTER column will be dropped since there isn't a convenient way to fill them.
- Missing values on the FAMI_ESTRATOVIVIENDA column will be filled with the School mode.
- Missing values on the FAMI_TIENEINTERNET column will be filled with the School mode.
- Missing values on the FAMI_TIENECOMPUTADOR column will be filled with the School mode.
- Missing values on the ESTU_DEDICACIONLECTURADIARIA column will be filled with the School mode.
- Missing values on the ESTU_HORASSEMANATRABAJA column will be filled with the School mode.


```python
# Records with missing values on the COLE_CARACTER column will be dropped since there isn't a convenient way to fill those
data_lite = data_lite.dropna(subset = ["COLE_CARACTER"])

# Missing values on the FAMI_ESTRATOVIVIENDA column will be filled with the School mode
f = lambda x: x.median() if np.issubdtype(x.dtype, np.number) else x.mode().iloc[0]

data_lite["FAMI_ESTRATOVIVIENDA"].fillna(data_lite.groupby("COLE_NATURALEZA")\
                                         ["FAMI_ESTRATOVIVIENDA"].transform(f),inplace=True)

# Missing values on the FAMI_TIENEINTERNET column will be filled with the School mode
data_lite["FAMI_TIENEINTERNET"].fillna(data_lite.groupby("COLE_NATURALEZA")\
                                       ["FAMI_TIENEINTERNET"].transform(f),inplace=True)

# Missing values on the FAMI_TIENECOMPUTADOR column will be filled with the School mode
data_lite["FAMI_TIENECOMPUTADOR"].fillna(data_lite.groupby("COLE_NATURALEZA")\
                                                    ["FAMI_TIENECOMPUTADOR"].transform(f),inplace=True)

# Missing values on the ESTU_DEDICACIONLECTURADIARIA column will be filled with the School mode
data_lite["ESTU_DEDICACIONLECTURADIARIA"].fillna(data_lite.groupby("COLE_NATURALEZA")\
                                                 ["ESTU_DEDICACIONLECTURADIARIA"].transform(f),inplace=True)

# Missing values on the ESTU_HORASSEMANATRABAJA column will be filled with the School mode
data_lite["ESTU_HORASSEMANATRABAJA"].fillna(data_lite.groupby("COLE_NATURALEZA")\
                                            ["ESTU_HORASSEMANATRABAJA"].transform(f),inplace=True)
```
