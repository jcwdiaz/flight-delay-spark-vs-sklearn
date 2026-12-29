# Flight Delay Prediction: PySpark MLlib vs. scikit-learn

When is a distributed framework like Spark worth the extra complexity? This project builds the same flight delay models in PySpark MLlib and scikit-learn, using 597,919 real U.S. flights, and compares accuracy and training speed.

I built this for CNT6148, Advanced Big Data Analytics, in the M.S. in Applied AI & IoT at Florida International University. The Spark work ran on a 3-node Google Cloud Dataproc cluster with the data stored in HDFS.

## Main results

| Framework | Model | Accuracy | Precision | Recall | ROC-AUC | Training time |
|---|---|---|---|---|---|---|
| scikit-learn | Logistic regression | 0.818 | 0.732 | 0.154 | 0.699 | 0.5 s |
| PySpark MLlib | Logistic regression | 0.817 | 0.731 | 0.154 | 0.700 | 15.2 s |
| scikit-learn | Random forest | 0.820 | 0.799 | 0.146 | 0.733 | 13.3 s |
| PySpark MLlib | Random forest | 0.819 | 0.751 | 0.154 | 0.728 | 68.3 s |

Precision and recall are for delayed flights.

- **Both frameworks predict equally well.** The choice between them did not change model quality.
- **scikit-learn trained faster at this size.** The data still fits on one machine, so Spark's overhead does not pay off yet. Exact times change from run to run.
- **Time spent taxiing before takeoff was the strongest predictor** in both frameworks.

![Training and prediction time](images/training_time.png)

![Feature importance](images/feature_importance.png)

## Limitations

- **The models miss most delays.** Recall is only about 15%. About 80% of flights arrive on time, so 82% accuracy is only slightly better than always guessing "on time." ROC-AUC is the fairer measure here.
- **These are not advance predictions.** Taxi-out and taxi-in are actual times, known only once the flight is under way or has landed. Predicting delays before departure would mean dropping them.
- **It covers one month.** Adding weather data and a full year of flights would be the next step.

## Data

[Reporting Carrier On-Time Performance](https://www.transtats.bts.gov), U.S. Bureau of Transportation Statistics, April 2026. The file is too large to include here. To get it, download April 2026 for all states with these fields: `YEAR, MONTH, DAY_OF_MONTH, DAY_OF_WEEK, FL_DATE, OP_UNIQUE_CARRIER, ORIGIN, DEST, CRS_DEP_TIME, DEP_TIME, DEP_DELAY, TAXI_OUT, TAXI_IN, CRS_ARR_TIME, ARR_TIME, ARR_DELAY, ARR_DEL15, CANCELLED, CRS_ELAPSED_TIME, DISTANCE`. Save it as `airline_ontime_real.csv`.

## How to run it

The notebook expects a Spark environment with HDFS, such as Google Cloud Dataproc with JupyterLab. The commands for loading the file into HDFS are in section 2 of the notebook, and the paths need to be changed to match your own user name.

The training times and Spark results come from the original cluster run. The data summary in section 4 was regenerated later from the same BTS file.

## Tools

Python, PySpark (MLlib), scikit-learn, Pandas, Google Cloud Dataproc, HDFS, Matplotlib

Built with AI assistance (Claude).

## Author

Juan-Carlos Diaz | [LinkedIn](https://linkedin.com/in/jcwonder)
