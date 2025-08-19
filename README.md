Flujo del análisis

1. **Preparación de datos**  
   - Limpieza de columnas irrelevantes y manejo de valores nulos.  
   - Creación de variable objetivo `Churn_Binario` (0 = No cancela, 1 = Cancela).  

2. **Análisis exploratorio**  
   - Distribución de la variable *churn* (detectar desbalance).  
   - Matriz de correlaciones numéricas.  
   - Relaciones clave: tipo de contrato, cargos y tiempo de permanencia.  

3. **Modelado predictivo**  
   - **Regresión Logística** (con normalización).  
   - **Random Forest** (sin normalización).  
   - Ambos modelos entrenados con `class_weight` para manejar el desbalance.  

4. **Evaluación de modelos**  
   - Métricas: **Accuracy, Precision, Recall, F1, ROC AUC**.  
   - **Matriz de confusión** para falsos positivos/negativos.  
   - **Curvas ROC** para comparar desempeño.  

5. **Explicabilidad**  
   - Importancia de variables (Random Forest).  
   - Coeficientes de la Regresión Logística (signo = dirección del efecto).  

6. **Conclusiones y recomendaciones**  
   - El churn está fuertemente asociado a: **contrato mensual, altos cargos, baja antigüedad y falta de servicios adicionales**.  
   - Estrategias de retención: incentivar contratos largos, acompañar clientes nuevos, flexibilizar precios y promover servicios extra.
