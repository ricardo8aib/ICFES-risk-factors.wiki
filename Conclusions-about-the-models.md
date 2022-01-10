### Conclusions about the models

Logistic Regression model has both the highest accuracy and the highest ROC score. It also has the lowest amount of false negatives and the highest recall which is really important in this context. Because of that and it's interpretability, Logistic Regression would be the most appropriate model for this project.


```python
# Logistic Regression
lr_coeficientes = list(lr.coef_[0])
features = list(df_balanced.drop("RISK_FLAG", axis = 1).columns)

lr_features_df = pd.DataFrame(columns = ["Feature", "Coefficient"])
lr_features_df["Feature"] = features
lr_features_df["Coefficient"] = lr_coeficientes
lr_features_df = lr_features_df.sort_values(by = "Coefficient", ascending = False, ignore_index = True)
print("Intercept value: ", lr.intercept_[0])
display(lr_features_df.head(12))

display(lr_features_df.tail(12))
```

    Intercept value:  -1.3152208032973831
    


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
      <th>Feature</th>
      <th>Coefficient</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>FAMI_ESTRATOVIVIENDA_Sin Estrato</td>
      <td>1.019007</td>
    </tr>
    <tr>
      <th>1</th>
      <td>ESTU_HORASSEMANATRABAJA_Más de 30 horas</td>
      <td>0.888376</td>
    </tr>
    <tr>
      <th>2</th>
      <td>ESTU_HORASSEMANATRABAJA_Entre 21 y 30 horas</td>
      <td>0.876519</td>
    </tr>
    <tr>
      <th>3</th>
      <td>FAMI_ESTRATOVIVIENDA_Estrato 6</td>
      <td>0.555737</td>
    </tr>
    <tr>
      <th>4</th>
      <td>COLE_CARACTER_NO APLICA</td>
      <td>0.511747</td>
    </tr>
    <tr>
      <th>5</th>
      <td>ESTU_HORASSEMANATRABAJA_Menos de 10 horas</td>
      <td>0.353549</td>
    </tr>
    <tr>
      <th>6</th>
      <td>FAMI_ESTRATOVIVIENDA_Estrato 4</td>
      <td>0.170936</td>
    </tr>
    <tr>
      <th>7</th>
      <td>ESTU_HORASSEMANATRABAJA_Entre 11 y 20 horas</td>
      <td>0.158041</td>
    </tr>
    <tr>
      <th>8</th>
      <td>EDAD</td>
      <td>0.145320</td>
    </tr>
    <tr>
      <th>9</th>
      <td>ESTU_GENERO_M</td>
      <td>0.131073</td>
    </tr>
    <tr>
      <th>10</th>
      <td>COLE_NATURALEZA_OFICIAL</td>
      <td>-0.110373</td>
    </tr>
    <tr>
      <th>11</th>
      <td>FAMI_ESTRATOVIVIENDA_Estrato 3</td>
      <td>-0.214338</td>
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
      <th>Feature</th>
      <th>Coefficient</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>11</th>
      <td>FAMI_ESTRATOVIVIENDA_Estrato 3</td>
      <td>-0.214338</td>
    </tr>
    <tr>
      <th>12</th>
      <td>ESTU_DEDICACIONLECTURADIARIA_No leo por entret...</td>
      <td>-0.221009</td>
    </tr>
    <tr>
      <th>13</th>
      <td>FAMI_TIENEINTERNET_Si</td>
      <td>-0.253937</td>
    </tr>
    <tr>
      <th>14</th>
      <td>FAMI_ESTRATOVIVIENDA_Estrato 2</td>
      <td>-0.268750</td>
    </tr>
    <tr>
      <th>15</th>
      <td>FAMI_TIENECOMPUTADOR_Si</td>
      <td>-0.356466</td>
    </tr>
    <tr>
      <th>16</th>
      <td>ESTU_DEDICACIONLECTURADIARIA_Más de 2 horas</td>
      <td>-0.489229</td>
    </tr>
    <tr>
      <th>17</th>
      <td>COLE_AREA_UBICACION_URBANO</td>
      <td>-0.677260</td>
    </tr>
    <tr>
      <th>18</th>
      <td>FAMI_ESTRATOVIVIENDA_Estrato 5</td>
      <td>-0.688835</td>
    </tr>
    <tr>
      <th>19</th>
      <td>ESTU_DEDICACIONLECTURADIARIA_Entre 1 y 2 horas</td>
      <td>-0.819909</td>
    </tr>
    <tr>
      <th>20</th>
      <td>COLE_CARACTER_TÉCNICO</td>
      <td>-0.823800</td>
    </tr>
    <tr>
      <th>21</th>
      <td>ESTU_DEDICACIONLECTURADIARIA_Entre 30 y 60 min...</td>
      <td>-0.841204</td>
    </tr>
    <tr>
      <th>22</th>
      <td>COLE_CARACTER_TÉCNICO/ACADÉMICO</td>
      <td>-0.916297</td>
    </tr>
  </tbody>
</table>
</div>


### Interpreting the model

The model can be explained using dot product as follows:  
The dot product of the coefficients and the features plus an intercept generates a raw model output.

![image-3.png](attachment:image-3.png)

This raw model output is the natural logatithm of an event's odds (being a student at risk in this case). Therefore the ecuation can be expressed like this:

![image-4.png](attachment:image-4.png)

If _βo+β1*x1+⋯+βk*xk_ = 1 then, the probability of being at risk is 0.5.  
If _βo+β1*x1+⋯+βk*xk_ > 0 then, the probability of being at risk is higher than 0.5.  
If _βo+β1*x1+⋯+βk*xk_ < 0 then, the probability of being at risk is lower than 0.5. 

Considering all probabilities higher than 0.5 as "student at risk", it can be concluded the following about the raw model output:

- For a positive raw model output predict "At risk"
- For a negative rwo model output predict "Not at risk"