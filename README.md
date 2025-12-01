# python_31
python_31


# Colorful Circle Example in Python

import matplotlib.pyplot as plt

# Circle properties
circle_colors = ['red', 'green', 'blue', 'yellow']  # Colors for different sections
radius = 1

# Create a figure and axis
fig, ax = plt.subplots()

# Draw a full circle with multiple colors (pie style)
ax.pie([1, 1, 1, 1], colors=circle_colors, radius=radius)

# Equal aspect ratio ensures the circle is round
ax.set_aspect('equal')

# Display the circle
plt.show()
