### When is a student considered as "at risk"?

A score above 250 is considered positive (**infobae.com**). Therefore, students with a score lower than 150 will be considered as "students at risk".   
A new column will be created to indicate if the student is at risk:


```python
risk_criteria = 150
risk_flag = np.array([1 if i < risk_criteria else 0 for i in data_lite["PUNT_GLOBAL"]])

df = data_lite.copy()
df["RISK_FLAG"] = risk_flag

cols_to_drop = ["PUNT_LECTURA_CRITICA", "DESEMP_LECTURA_CRITICA", "PUNT_MATEMATICAS",
               "DESEMP_MATEMATICAS", "PUNT_C_NATURALES", "DESEMP_C_NATURALES", "PUNT_GLOBAL",
               "PUNT_SOCIALES_CIUDADANAS", "DESEMP_SOCIALES_CIUDADANAS", "PUNT_INGLES",
               "COLE_NOMBRE_ESTABLECIMIENTO", "COLE_MCPIO_UBICACION"]
                
df_model = df.drop(cols_to_drop, axis=1)

# Creating a dummy dataframe
df_dummy = pd.get_dummies(df_model, drop_first = True)
```

### Dividing the data into train and test sets

The data will be balanced to have the same number of students at risk and students not at risk. 75% of the data will be used to train the models, and the remaining 25% to test them.


```python
# Importing train test split function
from sklearn.model_selection import train_test_split

df_risk = df_dummy[df_dummy["RISK_FLAG"] == 1]
df_not_risk = df_dummy[df_dummy["RISK_FLAG"] == 0]

df_not_risk = df_not_risk.sample(n=int(len(df_risk)*1.2), random_state = 1111)


df_balanced = pd.concat([df_not_risk, df_risk])
df_balanced = df_balanced.sample(n=len(df_risk)+len(df_not_risk), random_state = 1111)


y = df_balanced["RISK_FLAG"].values
X = df_balanced.drop("RISK_FLAG", axis = 1).values
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state = 1111, stratify = y)
```

### Initializing the models
The models to consider on this project are:
- Logistic Regression
- Decision Tree
- KNN
- Random Forest
- Ada Boost
- Voting Classifier


```python
# Importing the models
from sklearn.linear_model import LogisticRegression
from sklearn.tree import DecisionTreeClassifier
from sklearn.neighbors import KNeighborsClassifier as KNN
from sklearn.ensemble import RandomForestClassifier
from sklearn.ensemble import AdaBoostClassifier
from sklearn.ensemble import VotingClassifier

# Create the models
lr = LogisticRegression(random_state = 1111)
knn = KNN(n_neighbors = 6)
dt = DecisionTreeClassifier(criterion = 'gini', random_state = 1111, max_depth = round(len(df_dummy)**(1/2)))
rfc = RandomForestClassifier(n_estimators = 500 , min_samples_leaf = 0.12, random_state = 1111)
ada = AdaBoostClassifier(n_estimators = 50, random_state = 1111)
```

### Evaluating the models
The metrics to evaluate the models are accuracy and ROC score.


```python
# Importing the metrics
from sklearn.metrics import accuracy_score
from sklearn.metrics import roc_auc_score

classifiers = [("Logistic Regression", lr), ("K Nearest Neighbors", knn),("Classification Tree", dt),\
              ("Random Forest", rfc), ("Ada Boost", ada)]

vc = VotingClassifier(estimators = classifiers, voting='soft')

for clf_name, clf in classifiers:
    clf.fit(X_train, y_train)
    y_pred = clf.predict(X_test)
    
    y_pred_proba = clf.predict_proba(X_test)[:,1]
    roc_score = roc_auc_score(y_test, y_pred_proba)
    
    print('{:s} accuracy: {:.3f}'.format(clf_name, accuracy_score(y_test, y_pred)))
    print('{:s} ROC score: {:.3f}'.format(clf_name, roc_score))
    print('')
    
vc.fit(X_train, y_train)
y_pred_vc = vc.predict(X_test)
y_pred_proba_vc = vc.predict_proba(X_test)[:,1]
roc_score_vc = roc_auc_score(y_test, y_pred_proba_vc)
print('Voting Classifier accuracy: {:.3f}'.format(accuracy_score(y_test, y_pred_vc)))
print('Voting Classifier ROC score: {:.3f}'.format(roc_score_vc))
```

    Logistic Regression accuracy: 0.787
    Logistic Regression ROC score: 0.867
    
    K Nearest Neighbors accuracy: 0.677
    K Nearest Neighbors ROC score: 0.778
    
    Classification Tree accuracy: 0.685
    Classification Tree ROC score: 0.680
    
    Random Forest accuracy: 0.740
    Random Forest ROC score: 0.814
    
    Ada Boost accuracy: 0.783
    Ada Boost ROC score: 0.852
    
    Voting Classifier accuracy: 0.749
    Voting Classifier ROC score: 0.826
    

### ROC Curves


```python
# Importing libraries to plot the ROC curve
from sklearn.metrics import plot_roc_curve

sns.set()
fig, axes = plt.subplots(nrows = 2, ncols = 3, figsize = (18,12))

classifiers_roc = [("Logistic Regression", lr), ("K Nearest Neighbors", knn),("Classification Tree", dt),\
              ("Random Forest", rfc), ("Ada Boost", ada), ("Voting classifier", vc)]

for (clf_name, clf), idx in zip(classifiers_roc, axes.flatten()):
    clf.fit(X_train, y_train)
    plot_roc_curve(clf, X_test, y_test, ax = idx)
```


    
![png](https://github.com/ricardo8aib/ICFES-risk-factors/blob/main/images/roc-plots.png)
    


### Confusion Matrices


```python
from sklearn.metrics import confusion_matrix

sns.set()
fig, axes = plt.subplots(nrows = 2, ncols = 3, figsize = (18,12))

classifiers_matrix = [("Logistic Regression", lr), ("K Nearest Neighbors", knn),("Classification Tree", dt),\
              ("Random Forest", rfc), ("Ada Boost", ada), ("Voting classifier", vc)]


for (clf_name, clf), idx in zip(classifiers_matrix, axes.flatten()):

    conf_matrix = confusion_matrix(y_true = y_test, y_pred = clf.predict(X_test))
    idx.matshow(conf_matrix, cmap=plt.cm.Blues, alpha=0.3)
    
    for i in range(conf_matrix.shape[0]):
        for j in range(conf_matrix.shape[1]):
            idx.text(x=j, y=i,s=conf_matrix[i, j], va='center', ha='center', size='xx-large')
        
    idx.set_xlabel('Predictions', fontsize=12)
    idx.set_ylabel('Actuals', fontsize=12)
    idx.set_title(clf_name, fontsize=12)
```


    
![png](https://github.com/ricardo8aib/ICFES-risk-factors/blob/main/images/matrices.png)