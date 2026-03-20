# Image Compression

This project implements the **K-means clustering algorithm** from scratch and applies it to **image compression**.

The main goal of the project is to show how unsupervised learning can group similar data points into clusters and then use those clusters in a practical way. After first building intuition on a sample 2D dataset, the project uses K-means to reduce the number of colors in an image to a small set of representative colors, allowing the image to be compressed while still preserving most of its visual structure.

This project was a great way to understand how clustering works algorithmically, not just conceptually.

---
![Homepage Screenshot](./ss/fish.png)
![Homepage Screenshot](./ss/graph.png)

## What this project is

This project is a Python implementation of **K-means clustering** with two main goals:

1. **Understand how K-means works on a simple dataset**
2. **Use K-means for image compression by reducing the number of colors in an image**

Instead of treating K-means as a black-box library call, this project implements the core steps manually:

- assigning each point to the nearest centroid
- recomputing centroid locations as the mean of assigned points
- repeating the process until the clusters stabilize

That same logic is then applied to image pixels, where each pixel becomes a point in RGB space.

---

## Why this project is interesting

K-means is one of the most important introductory unsupervised learning algorithms because it shows how data can be grouped without labeled outputs.

What makes this project especially interesting is that it takes that abstract idea and applies it to something visual and intuitive: **image compression**.

Instead of storing thousands of possible colors in an image, the algorithm identifies a smaller set of representative colors and replaces each pixel with the closest cluster centroid. This reduces the information needed to store the image while still keeping the main visual features recognizable.

So this project is both:
- an algorithm implementation exercise
- and a practical machine learning application

---

## Core idea behind K-means

K-means clustering tries to group similar data points together into `K` clusters.

It works iteratively:

1. initialize `K` centroids
2. assign each point to the nearest centroid
3. recompute each centroid as the mean of the points assigned to it
4. repeat until the centroids stabilize

The algorithm always converges, but the final result depends on the initial centroid positions. That is why random initialization is often used multiple times in practice.

---

## Project structure

This project is divided into two main parts:

### 1. Implementing K-means
In this section, the core algorithm is built manually by implementing:

- `find_closest_centroids`
- `compute_centroids`

These are the two most important steps in K-means:
- cluster assignment
- centroid update

### 2. Applying K-means to image compression
In this section, the image is treated as a dataset where:
- each pixel is a data point
- each point has 3 features: red, green, blue

The algorithm is then used to reduce the image to a fixed number of colors, such as `K = 16`.

---

## Implemented functions

### `find_closest_centroids(X, centroids)`
This function assigns each example in the dataset to the nearest centroid by computing squared Euclidean distance.

It answers the question:

**Which centroid is each point closest to?**

### `compute_centroids(X, idx, K)`
This function recomputes the centroid positions by taking the mean of all points assigned to each cluster.

It answers the question:

**Given the current assignments, where should the centroid move next?**

---

## Sample dataset phase

Before applying K-means to images, the algorithm is first tested on a simple 2D dataset.

This is useful because it makes the clustering process easier to visualize. You can actually see:
- how points get assigned
- how centroids move
- how the algorithm converges over multiple iterations

This part helps build intuition before moving to higher-dimensional RGB data.

---

## Random initialization

One important lesson in K-means is that the algorithm depends on where the centroids start.

This project includes random centroid initialization by selecting random examples from the dataset. Running K-means multiple times with different initial centroids can produce different clusterings, and in practice the best result is often chosen using the lowest distortion or cost.

This reinforces an important idea in machine learning:

**the algorithm may converge, but not always to the best possible solution.**

---

## Image compression with K-means

The most practical part of this project is using K-means for image compression.

In a standard RGB image, each pixel stores three 8-bit values:
- red
- green
- blue

That means each pixel uses **24 bits**.

Instead of allowing every pixel to keep its full original color, K-means finds a smaller set of representative colors. For example, with `K = 16`, the image is reduced to just **16 centroid colors**.

Each original pixel is then replaced with the nearest centroid color.

This means the compressed image only needs:
- the 16 stored centroid colors
- the index of the closest centroid for each pixel

That dramatically reduces storage requirements.

---

## Compression result

For a `128 x 128` image:

- original size:
  - `128 × 128 × 24 = 393,216 bits`

- compressed size with `K = 16`:
  - `16 × 24 + 128 × 128 × 4 = 65,920 bits`

This gives roughly a **6x compression factor**.

Even though some compression artifacts appear, the recovered image still preserves most of the original structure and color relationships.

---

## Tech stack

This project was built with:

- **Python**
- **NumPy**
- **Matplotlib**

### Libraries used
- **NumPy** for vectorized numerical computation
- **Matplotlib** for plotting the 2D dataset, centroid movement, RGB clustering, and image reconstruction
- **utils.py** for helper methods used in the notebook

---

## What I learned

This project helped me understand K-means much more deeply because I had to implement the key steps myself.

Some of the main things I learned were:

- how iterative clustering works
- how centroid assignment and recomputation interact
- why initialization matters
- how clustering can be visualized on simple datasets
- how image pixels can be treated as data points in feature space
- how unsupervised learning can be used for compression

It also reinforced a broader machine learning lesson:

**simple algorithms can still have very practical and visually impressive applications.**

---

## Why this project matters

This project is a strong example of how machine learning ideas can move from theory into application.

K-means is often introduced as a basic clustering algorithm, but this project shows that it can be used to solve a real problem in a clean and intuitive way.

By implementing the algorithm from scratch and then applying it to image compression, the project connects:
- mathematical intuition
- algorithm design
- data representation
- and practical ML usage

---

## Running the project

### Requirements

Install the required Python packages:

```bash
pip install numpy matplotlib
