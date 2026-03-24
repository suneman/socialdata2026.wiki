## Intro

Welcome to the wiki for the course [_Social data analysis and visualization_ (02806)](https://kurser.dtu.dk/course/2025-2026/02806) offered by the [Technical University of Denmark](http://www.dtu.dk). This is the main page, where you can access the weekly exercises. If you take a look in the side-bar, you can read about the administrative details (including a very useful course overview), assignments, books, and more.

The class is taught flipped classroom style, where the the lecture and homework elements of a course are reversed. You'll be able to view short video lectures before (or during) the class session, so in-class time can be devoted to exercises, projects, or discussions. Check out the first lecture to learn more.

Practical Info:
 * **Class location**: Building 358, Auditorium 060A, 060B
 * **Timing**: Classes start Tuesdays at 9:00
 * **Equipment**: You will need *a laptop work on* and *headphones*.
 * **Communication**: Is via Teams, you can find a link to the Teams space on DTU Learn.

For details on deadlines, etc, check out the [course overview](https://github.com/suneman/socialdata2026/wiki/Course-Overview).

## Assignments

* You can find Assignment 1 [here](https://github.com/suneman/socialdata2026/blob/main/assignments/Assignment1.ipynb).
* You can find Assignment 2 [here](https://github.com/suneman/socialdata2026/blob/main/assignments/Assignment2.ipynb).

## Lectures

* **[Before week 1: Python BootCamp.](https://suneman.github.io/socialdata2026/lectures/PythonBootcamp.html)** ([notebook](https://github.com/suneman/socialdata2026/blob/main/lectures/PythonBootcamp.ipynb)) Python is the key tool we use in this class. If you don't feel 100% comfortable with Python, this notebook offers a quick refresher course. You will learn about installing python, about `jupyter notebooks`. By the end of this thing, you'll know enough to get going with the course.

    * Reading I: [This `pandas` Tutorial](https://pandas.pydata.org/pandas-docs/stable/user_guide/10min.html). Just work through the examples in your own Jupyter Notebook.

* **[Week 1: Introduction.](https://suneman.github.io/socialdata2026/lectures/Week1.html)** ([notebook](https://github.com/suneman/socialdata2026/blob/main/lectures/Week1.ipynb)) This week is all about getting started. It's a light load, since we want everyone to get a good start, especially if you're not a Python Ninja, just yet. Thus, there's room for prep, making sure you're all on top of Python, etc. 

    * Reading: We'll be looking into crime patterns. You may optionally take a look at [this article](https://www.science.org/content/article/can-predictive-policing-prevent-crime-it-happens) from Science Magazine to get a bit deeper sense of the topic.


* **[Week 2: Let the data science begin.](https://suneman.github.io/socialdata2026/lectures/Week2.html)** ([notebook](https://github.com/suneman/socialdata2026/blob/main/lectures/Week2.ipynb)) Ok. So now that everyone's up to speed with Python, we'll start with a little intro on "nice plots". Next you'll tackle one of the messiest but most important skills in data science: merging imperfect datasets. You'll combine SF crime data from two different time periods (2003-2018 and 2018-present) that use different schemas and categories, then use your unified 20+ year dataset to explore temporal patterns and experiment with new visualization techniques. Hopefully you'll learn that just calculating simple distributions (and conditional distributions) can teach you A LOT about a dataset. 
    
    * Reading: No reading this week. Just fun with coding.

* **[Week 3: Visualization theory and practice.](https://suneman.github.io/socialdata2026/lectures/Week3.html)** ([notebook](https://github.com/suneman/socialdata2026/blob/main/lectures/Week3.ipynb)) This week we go deeper into both data analysis and visualization theory. You'll start by exploring how crime profiles differ across SF's police districts using conditional probabilities, then discover why summary statistics can be misleading through Anscombe's quartet and the Datasaurus Dozen. After that, we dig into visualization theory — reading from *Data Analysis with Open Source Tools* (DAOST), and put it into practice by recreating classic plot types (jitter plots, histograms, KDEs, probability plots, box plots) using the crime data. 

    * Reading: DAOST Chapter 2 (available on Teams under `Shared: Documents > General`).

* **[Week 4: Visualizing 2-Variable Data and More](https://suneman.github.io/socialdata2026/lectures/Week4.html)** ([notebook](https://github.com/suneman/socialdata2026/blob/main/lectures/Week4.ipynb)) This week we add more tools to your data science toolkit. First, more visualization theory — this time on data encodings and which visual channels your eye can actually parse. Then you'll dig into two-variable relationships: semi-log and loglog plots to reveal hidden structure in your data, and a deep dive into whether SF theft follows a power-law spatial distribution (the results have implications for how we think about "dangerous neighborhoods"). Finally, you'll build pairwise scatterplots for your Personal Focus Crimes and implement linear regression from scratch (no black boxes) to find out which crime types march to the same weekly beat, and which ones are completely out of sync.

    * Reading: DAOST Chapter 3 (available on Teams as last week).

* **[Week 5: Geospatial Analysis.](https://suneman.github.io/socialdata2026/lectures/Week5.html)** ([notebook](https://github.com/suneman/socialdata2026/blob/main/lectures/Week5.ipynb)) This week is all about the geospatial dimension of the data, an aspect we've mostly set aside until now. You'll start by creating choropleth maps with Plotly and GeoJSON shapefiles, putting the district-level crime ratios you computed in Week 3 directly onto a map. Then you'll switch to Folium to plot raw data points, density heatmaps, and animated "movies" showing how crime hotspots shift over time. The week closes with an open-ended spatio-temporal analysis where you bring together everything you've learned across the course.

    * Reading: ["How to: Folium for maps, heatmaps & time data"](https://www.kaggle.com/daveianhickey/how-to-folium-for-maps-heatmaps-time-data) — work through this before tackling Part 2. **Note**: some tile examples in the tutorial are broken (Stamen tiles shut down in 2023); use `tiles='OpenStreetMap'` as needed.

* **[Week 6: Interactive and Explanatory Visualization.](https://suneman.github.io/socialdata2026/lectures/Week6.html)** ([notebook](https://github.com/suneman/socialdata2026/blob/main/lectures/Week6.ipynb)) A lighter week after a lot of work the past few lectures. You'll start with a video on explanatory dataviz principles, then build interactive Plotly charts (overlay bar charts with toggleable legends and animated line charts that show how hourly crime patterns evolve year by year). Then we wrap up with a reading from Segel & Heer's research on narrative visualization, and connecting to the interactive dataviz to the predictive policing debate from Week 1.

    * Reading: Segel & Heer, [Narrative Visualization: Telling Stories with Data](http://vis.stanford.edu/files/2010-Narrative-InfoVis.pdf), sections 1–3.

* **[Week 7: Building Your Website.](https://suneman.github.io/socialdata2026/lectures/Week7.html)** ([notebook](https://github.com/suneman/socialdata2026/blob/main/lectures/Week7.ipynb)) A change of pace this week! No data analysis, no new plot types. Instead, you'll build a free website on GitHub Pages. It's going to be a place where you can publish your interactive visualizations and, starting next week, tell data stories. You'll get inspired by professional data viz sites, play with HTML in the notebook, set up your GitHub Pages repo, export your Plotly/Folium/matplotlib visualizations onto the web, and use iterative LLM prompting to design a polished site. By the end, you'll have a live site at `USERNAME.github.io` with interactive content.

    * Reading: No reading this week, just fun with creating a website.

* **[Week 8: Data Story Micro-Project.](https://suneman.github.io/socialdata2026/lectures/Week8.html)** ([notebook](https://github.com/suneman/socialdata2026/blob/main/lectures/Week8.ipynb)) A dress rehearsal for the final project. You'll finish the Segel & Heer paper (sections 4–6) and learn about narrative genres and design patterns, then put it all together by creating a short data story — a magazine-style narrative piece about SF crime, published on your GitHub Pages site. Three visualizations (one static, one map, one interactive Plotly), keeping the word count down, and shining a critical light on what your data can and can't show.

    * Reading: Segel & Heer, [Narrative Visualization: Telling Stories with Data](http://vis.stanford.edu/files/2010-Narrative-InfoVis.pdf), sections 4–6.

