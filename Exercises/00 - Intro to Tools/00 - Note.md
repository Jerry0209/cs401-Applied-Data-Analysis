
# Reference
* https://matplotlib.org/stable/gallery/



```Python

t = np.linspace(0,1,200)

for i in range(1,20):

plt.plot(t, np.sin(2*np.pi*t-t[10*i]), color="blue", label="Shifted sine waves" if i == 1 else None)

plt.plot(t, np.cos(2*np.pi*t-t[10*i]), color="red", label="Shifted cosine waves" if i == 1 else None)

  

plt.title('Sine & Cosine')

plt.xlabel('Time')

plt.ylabel('Amplitude')

plt.legend()

```

```python
def plot_norm(mean=0, sd=5, skew=0):
    # Generate observations for the histogram
    samples = skewnorm.rvs(
        a=skew,
        loc=mean,
        scale=sd,
        size=100_000,
        random_state=42
    )

    # Coordinates for the theoretical curve
    x = np.linspace(mean - 5 * sd, mean + 5 * sd, 500)
    density = skewnorm.pdf(
        x,
        a=skew,
        loc=mean,
        scale=sd
    )

    # density=True puts the histogram and PDF on the same scale
    plt.hist(
        samples,
        bins=100,
        density=True,
        alpha=0.5,
        label="Random samples"
    )

    plt.plot(
        x,
        density,
        color="red",
        linewidth=3,
        label="Theoretical PDF"
    )

    plt.xlabel("Value")
    plt.ylabel("Probability density")
    plt.title("Skew-normal distribution")
    plt.legend()
    plt.show()
    
    
    plt.hist(skewnorm.rvs(...))  # histogram of sampled observations
	plt.plot(x, skewnorm.pdf(...))  # smooth theoretical curve

```