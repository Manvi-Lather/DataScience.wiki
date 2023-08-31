
# _**# When to use .predict and .predict_proba to predict the accuracy of a classification model**_

In binary classification, the main goal is to predict whether something belongs to one group or another. Think about predicting whether a student will pass an exam or not.

## # Y_pred = model.predict(X_test_data):

When we use this, we ask the model to give us a straight answer. It tells us if the student will pass (yes) or fail (no) based on what it knows. It's like a teacher saying, "Yes, the student will pass" or "No, the student won't pass." This gives us a simple answer without explaining how sure the teacher is.

## # Y_pred = model.predict_proba(X_test_data)[:,1]:

When we use this, we're asking the model for a bit more information. It's like asking the teacher not only if the student will pass but also how confident they are about that answer. The model tells us the chance the student will pass (between 0% and 100%). If it says 80%, it means it's quite sure the student will pass. If it says 20%, it's not so sure.


Just like asking if it will rain tomorrow. You can ask if it will rain (yes or no) or ask for more details, like how much it thinks it will rain (30% chance or 70% chance). If you have observed the weather app on our phones, it gives us the probability. 


So, in simple words, using "Predict" gives us a clear answer like "Yes" or "No." But using "Predict Probability" gives us more details about how sure the model is about its answer. In other words, it's useful when you want more detailed information about the model's confidence in its predictions.

To conclude, it's often handy to use predict_proba when you want to make decisions based on a threshold you choose yourself, especially in scenarios where false positives or false negatives have different consequences.

-- i have to attach python notebook to this 
