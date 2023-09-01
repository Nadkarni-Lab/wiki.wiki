(Note: needs to be updated)

These resources are meant for people looking to break into data science without a computer science background, particularly those interested in healthcare research. This is a compilation of some of the best resources we’ve found over the past two years. It is far from comprehensive, and we welcome additions.

Start here. Start with learning python, using the Code Academy course to get your feet wet in understanding the basics. Assess your comfort with linear algebra and traditional statistics. Supplement with resources like 3blue1brown’s YouTube series as you see fit. Watch his series on the math behind deep learning to understand the 40,000-foot view.

Pick a machine learning package that will be your primary. This should mostly be determined by what the people around you who you can lean on for help use. You can always learn other ones and it will ultimately be beneficial to be proficient in each, but try to pick one to begin. Most work in the lab is currently done using PyTorch.

Push yourself to finish Andrew Ng’s Machine Learning and Deep Learning courses as quickly as possible. They are both excellent resources. Tailor to what you need for your work and begin to supplement with other resources. The newer AI for Medical Diagnosis specialization they have put out on Coursera is also excellent and a great way to see this information applied. From there begin to practice building things. It is one thing to learn from homework and an entirely different one to tackle it with real data. The sooner you get to building things for yourself the sooner it will begin to click.

**Python**
**Beginner**
- CodeAcademy – Learn Python
While you will almost certainly code in Python 3 rather than Python 2, the differences are minimal. The Python 2 version is completely free while the Python 3 version has a free trial. This is a great interactive approach to beginning to learn Python.
https://www.codecademy.com/learn/learn-python
- Coursera- Python for Everybody
Basic introduction
Course- https://www.coursera.org/learn/python?specialization=python
Accompanying free book (pdf) and other materials- https://www.py4e.com
- Youtube series- Introduction to Python 3 Programming by sentdex
15 videos, about 10-15 minutes each. Explains basics well.
https://www.youtube.com/watch?v=eXBD2bB9-RA&list=PLQVvvaa0QuDeAams7fkdcwOGBpGdHpXln
- Youtube series- Git and Github for Poets
Good introduction to Github, also includes a short video on using terminal (video 5). A little over 2 hours; can watch at 1.5 speed.
https://www.youtube.com/watch?v=BCQHnlnPusY&list=PLRqwX-V7Uu6ZF9C0YMKuns9sLDzK6zoiV&index=1
- Website- brief Terminal tutorial
https://course.fast.ai/terminal_tutorial.html
- Website- brief Tmux tutorial (optional)
https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/
Tmux allows processes (including Jupyter notebook) to continue on the server even if you get disconnected when using ssh. It also allows multiple processes to be run at the same time.
- Website- brief pandas tutorial
https://pandas.pydata.org/pandas-docs/stable/getting_started/10min.html

**Intermediate**
- Coursera- Introduction to Data Science in Python
Includes introduction to pandas
https://www.coursera.org/learn/python-data-analysis?specialization=data-science-python
- Online book- iPython
Basics of interactive computing, including a chapter on using github
https://ipython-books.github.io
- Debugging with PyCharm - Applied but super important skill https://www.jetbrains.com/help/pycharm/debugging-python-code.html
- Debugging with Python-pdb - Applied but super important skill https://realpython.com/python-debugging-pdb/
 
**Machine Learning** 
**Beginner**
- Book- Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow
A very good book that explains both basic concepts and practical aspects of programming
https://www.amazon.com/Hands-Machine-Learning-Scikit-Learn-TensorFlow/dp/1492032646/ref=sr_1_3
- Coursera- Machine Learning by Andrew Ng
Great introduction to machine learning, recommended by many. Gets pretty detailed. Uses Matlab/Octave, but you can skip the exercises or do them in Python and look at Python solutions posted on Github.
https://www.coursera.org/learn/machine-learning
Here is the more detailed full Stanford course- https://www.youtube.com/watch?v=UzxYlbK2c7E&list=PLA89DCFA6ADACE599 and accompanying website- http://cs229.stanford.edu
- Google - Machine Learning Crash Course
Made for Google engineers who want to learn more about ML and made freely available. It’s very good and not too long, broken up into clear sections. Only limitation is the examples are going to use TensorFlow specifically.
https://developers.google.com/machine-learning/crash-course
- Youtube series- Machine Learning with Python by sentdex
72-video series on ML including deep learning. You can pick and choose what is relevant to you.
https://www.youtube.com/watch?v=OGxgnH8y2NM&list=PLQVvvaa0QuDfKTOs3Keq_kaG2P55YRn5v
- Podcast- Machine Learning Guide
Created by someone while they were learning machine learning, so there may be some mistakes, but this is as decent choice if you're looking for a resource to use during commutes, etc. (Fyi, one of the books frequently recommended in the podcast, The Master Algorithm, is somewhat interesting but isn't particularly practical)
http://ocdevel.com/mlg
- DZone - NLP Tutorial Using Python NLTK Simple examples of NLP with Python package NLTK https://dzone.com/articles/nlp-tutorial-using-python-nltk-simple-examples
- TFLearn Tutorials Website dedicated to tutorials on TensorFlow! http://tflearn.org/tutorials/

**Intermediate**
- Coursera - DeepLearning.ai by Andrew Ng
Very detailed course on deep learning. If you're going through it carefully, it would probably take a couple of weeks of full-time effort, and you'd come out with a good understanding of deep learning concepts. Goes through basic concepts clearly, then goes through details of various CNN and RNN models. Exercises are in Jupyter Notebooks (there are solutions posted by individuals on Github if you get stuck). Most of it is in numpy, then moves on to TensorFlow and a bit of Keras.
https://www.coursera.org/specializations/deep-learning
Here is the full Stanford version of the course- https://www.youtube.com/watch?v=PySo_6S4ZAg&list=PLoROMvodv4rOABXSygHTsbvUz4G_YQhOb and the accompanying website- https://cs230.stanford.edu
- Coursera – AI for Medical Diagnosis
Great continuation of the Deeplearning.AI Andrew Ng work run by one of his PhD students. 
https://www.coursera.org/learn/ai-for-medical-diagnosis/
- Youtube series- Linear Algebra, Deep Learning Math, etc by 3blue1brown
Cannot recommend highly enough. The linear algebra and deep learning series are both phenomenal. https://www.youtube.com/watch?v=fNk_zzaMoSs&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab
- Youtube series- Deep Learning with Python, TensorFlow, and Keras by sentdex
11-video series, most videos less than 20 minutes
https://www.youtube.com/watch?v=wQ8BIBpya2k&list=PLQVvvaa0QuDfhTox0AjmQ6tvTgMBZBEXN
- Coursera- Math for Machine Learning by Imperial College of London
Khan Academy courses on statistics, calculus, and linear algebra are often recommended for ML learners, but this relatively new course focuses on just the math skills relevant for machine learning.
https://www.coursera.org/specializations/mathematics-machine-learning
- Coursera- Applied Machine Learning in Python by University of Michigan This course will introduce the learner to applied machine learning, focusing more on the techniques and methods than on the statistics behind these methods. The course will start with a discussion of how machine learning is different than descriptive statistics, and introduce the scikit learn toolkit through a tutorial. https://www.coursera.org/learn/python-machine-learning

**Implementation Examples:**
- Tutorial for Building a Leaf Classification App: https://colab.research.google.com/drive/1b50WxRu4qjMuxH2SKgALeuVptBWBHb0q
○	finding computer vision datasets and pretrained models 📖
○	fine-tuning an image classifier model on new data 👾
○	building a computer vision app you can run on your phone or laptop 📷
○	measuring the performance of a classification model on test data and the real world 📈
In addition to Python and Machine Learning, it may be helpful to learn R and biostatistics:
●	The Harvard Catalyst certificate course is a very popular biostatistics course even among those who have completed HSPH's introductory biostats courses. It's a 35-week online course, and you can go through the exercises in R. The application deadline is usually early August- https://catalyst.harvard.edu/services/biostatscertificate/
●	Also, the book Intuitive Biostatistics by Harvey Motulsky is light on mathematics and does a great job of explaining biostatistical concepts that often trip people up, like interpreting p-values- https://www.amazon.com/Intuitive-Biostatistics-Nonmathematical-Statistical-Thinking/dp/0190643560/ref=sr_1_3


**Keeping current**
- Doctor Penguin
Weekly newsletter on new ML in medicine papers 
http://doctorpenguin.com/newsletters
- Make your own PubMed digest
You can make your own weekly pubmed lit search if you make a pubmed account and go to Saved Search Settings. I have mine sent to me every sunday. Here’s the search profile I use for cardiology/radiology-based ML papers
> (("artificial intelligence"[MeSH Terms] OR ("artificial"[All Fields] AND "intelligence"[All Fields]) OR "artificial intelligence"[All Fields]) OR ("deep learning"[MeSH Terms] OR ("deep"[All Fields] AND "learning"[All Fields]) OR "deep learning"[All Fields])) AND (("cardiology"[MeSH Terms] OR "cardiology"[All Fields]) OR ("echocardiography"[MeSH Terms] OR "echocardiography"[All Fields]) OR ("radionuclide imaging"[MeSH Terms] OR ("radionuclide"[All Fields] AND "imaging"[All Fields]) OR "radionuclide imaging"[All Fields] OR ("nuclear"[All Fields] AND "medicine"[All Fields]) OR "nuclear medicine"[All Fields] OR "nuclear medicine"[MeSH Terms] OR ("nuclear"[All Fields] AND "medicine"[All Fields])) OR (("heart"[MeSH Terms] OR "heart"[All Fields] OR "cardiac"[All Fields]) AND ("tomography, x-ray computed"[MeSH Terms] OR ("tomography"[All Fields] AND "x-ray"[All Fields] AND "computed"[All Fields]) OR "x-ray computed tomography"[All Fields] OR ("computed"[All Fields] AND "tomography"[All Fields]) OR "computed tomography"[All Fields])) OR (("heart"[MeSH Terms] OR "heart"[All Fields] OR "cardiac"[All Fields]) AND ("magnetic resonance spectroscopy"[MeSH Terms] OR ("magnetic"[All Fields] AND "resonance"[All Fields] AND "spectroscopy"[All Fields]) OR "magnetic resonance spectroscopy"[All Fields] OR ("magnetic"[All Fields] AND "resonance"[All Fields]) OR "magnetic resonance"[All Fields])))
- MIT Annual Deep Learning State of the Art
Great one hour review of deep learning advances done every year by Lex Fridman who also has a good podcast.
https://www.youtube.com/watch?v=0VH1Lim8gL8&list=PLrAXtmErZgOeiKm4sgNOknGvNjby9efdf
- Edge for Scholars
Great general advice about academia, grant funding, writing, balancing workload, etc
https://edgeforscholars.org/
