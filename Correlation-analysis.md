### Exploratory Data Analysis

The following is a correlation matrix to explore the relationship between the scores in each of the sections of the test:


```python
score_columns = ["PUNT_LECTURA_CRITICA","DESEMP_LECTURA_CRITICA", "PUNT_MATEMATICAS", "DESEMP_MATEMATICAS", \
"PUNT_C_NATURALES", "DESEMP_C_NATURALES", "PUNT_SOCIALES_CIUDADANAS",\
"DESEMP_SOCIALES_CIUDADANAS","PUNT_INGLES", "PUNT_GLOBAL"]

df_correlation = data_lite[score_columns].corr()

mask = np.triu(np.ones_like(df_correlation, dtype=bool))
f, ax = plt.subplots(figsize=(11, 9))

cmap = sns.diverging_palette(230, 20, as_cmap=True)

sns.heatmap(df_correlation, mask=mask, cmap=cmap, vmax=1, center=0,
            square=True, linewidths=.5, cbar_kws={"shrink": .5}, annot=True)
```




    
![png](https://github.com/ricardo8aib/ICFES-risk-factors/blob/main/images/heatmap.png)
    


All scores columns seem to be strongly correlated with the global score (**PUNT_GLOBAL**). Therefore, PUNT_GLOBAL will be the only score-related column considered for the rest of this project.

### Exploratory Data Analysis

 #### 1. ICFES performance across Atlantico's cities


```python
fig, ax = plt.subplots(figsize = (18,10))

# Ordenar los valores
orden = data_lite.groupby(by=["COLE_MCPIO_UBICACION"])["PUNT_GLOBAL"].mean().reset_index()
orden = orden.sort_values('PUNT_GLOBAL', ascending=False)["COLE_MCPIO_UBICACION"]

ax = sns.boxplot(x="COLE_MCPIO_UBICACION", y="PUNT_GLOBAL", data=data_lite, palette="Set3", order = orden)
plt.xticks(rotation=60)

plt.show()
```


    
![png](https://github.com/ricardo8aib/ICFES-risk-factors/blob/main/images/box-plot-1.png)
    


 #### 2. Students across Atlantico's cities


```python
fig, ax = plt.subplots(figsize = (18,10))
ax = sns.countplot(x="COLE_MCPIO_UBICACION", data=data_lite, palette="Set3", order = orden)
plt.xticks(rotation=60)
plt.show()
```


    
![png](https://github.com/ricardo8aib/ICFES-risk-factors/blob/main/images/bar-plot-1.png)
    


 #### 3. Relationship between number of students per school and Global score 


```python
agg_method = {"PUNT_GLOBAL":"mean", "ESTU_GENERO":"count"}
grouped_dep =data_lite.groupby("COLE_NOMBRE_ESTABLECIMIENTO").agg(agg_method).reset_index()
grouped_dep.columns = ["Nombre_colegio", "promedio", "numero_estudiantes"]
grouped_dep = grouped_dep[grouped_dep["numero_estudiantes"]>10].sort_values("promedio", ascending=False)

fig, ax = plt.subplots(figsize = (15,8))
sns.set_theme(style="darkgrid")
sns.regplot(data = grouped_dep, x = "numero_estudiantes", y = "promedio", ax = ax)
plt.show()
```


    
![png](https://github.com/ricardo8aib/ICFES-risk-factors/blob/main/images/reg-plot-1.png)
    


 #### 4. Relationship between age and Global score 


```python
fig, ax = plt.subplots(figsize = (15,8))
sns.set_theme(style="darkgrid")
sns.regplot(data = data_lite,x="EDAD",y="PUNT_GLOBAL",ax=ax,color="g", scatter_kws={'s':2})
plt.show()
```


    
![png](https://github.com/ricardo8aib/ICFES-risk-factors/blob/main/images/age-reg-plot.png)
    


#### 5. Number of students by categorical variables


```python
cols_to_plot = ["ESTU_GENERO","FAMI_ESTRATOVIVIENDA","FAMI_TIENEINTERNET","FAMI_TIENECOMPUTADOR",\
                "ESTU_DEDICACIONLECTURADIARIA","ESTU_HORASSEMANATRABAJA", "COLE_NATURALEZA",\
                "COLE_CARACTER", "COLE_AREA_UBICACION"]



fig, axs = plt.subplots(nrows=3, ncols=3, figsize=(20,25))

for col, axis in zip(cols_to_plot, axs.flatten()):
    orden_df = data_lite.groupby(by=[col])["PUNT_GLOBAL"].count().reset_index()
    orden_list = orden_df.sort_values('PUNT_GLOBAL', ascending=False)[col]

    sns.countplot(x=col, data=data_lite, palette="Set3", ax = axis, order = orden_list)
    axis.tick_params(axis='x', rotation=15)
```


    
![png](https://github.com/ricardo8aib/ICFES-risk-factors/blob/main/images/bar-plots.png)
    


#### 6. Global score by categorical variables


```python
cols_to_plot = ["ESTU_GENERO","FAMI_ESTRATOVIVIENDA","FAMI_TIENEINTERNET","FAMI_TIENECOMPUTADOR",\
                "ESTU_DEDICACIONLECTURADIARIA","ESTU_HORASSEMANATRABAJA", "COLE_NATURALEZA",\
                "COLE_CARACTER", "COLE_AREA_UBICACION"]

fig, axes = plt.subplots(nrows=3, ncols=3, figsize=(20,25), sharey=True)

for col, axis in zip(cols_to_plot, axes.flatten()):
    orden_df = data_lite.groupby(by=[col])["PUNT_GLOBAL"].mean().reset_index()
    orden_list = orden_df.sort_values('PUNT_GLOBAL', ascending=False)[col]
    sns.boxplot(x=col, y="PUNT_GLOBAL", data=data_lite, palette="Set3", ax = axis, order = orden_list)
    axis.tick_params(axis='x', rotation=30)
    
plt.show()
```


    
![png](https://github.com/ricardo8aib/ICFES-risk-factors/blob/main/images/box-plots.png)
    


### EDA conclusions
1. There seems to be a slight relationship between a school's number of students and the global score.
2. Age and global score are negatively correlated.
3. Students with internet access tend to have higher scores.
4. Students with computers tend to have higher scores.
5. Students that read often tend to have higher scores than those who don't.
6. Students that don't work tend to have higher scores than those who work.
7. Private school students tend to have higher scores than public school students.
8. Rural schools tend to have lower scores.