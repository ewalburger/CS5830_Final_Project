# CS-5830 Final Project

Effects of AI on Internet Stability

Emberly Walburger and Toby Reid

## Setup

1. Install Python packages as found in the [Requirements file](./requirements.txt).
1. Run the [Jupyter Notebook](./final-project.ipynb).

## Sources Used

Not all of these sources were used in the final database, but they were used to give us a general baseline.

* 50 major outages since 1990: <https://outage-archive.jonathanrreed.com/archives/>
* Timeline of major outages since 2022: <https://www.thousandeyes.com/resources/internet-outages-timeline>
* Major outages in the past year: <https://outagedb.com/events/>
* Major cloud service outages since 2020: <https://controlplane.com/cloud-outage-tracker>
  * full list of 83 outages since 2020: <https://controlplane.com/blog/post/cloud-outage-tracker>
* AWS service history (goes back 1 year): <https://health.aws.amazon.com/health/status>
* A source that says it has a massive dataset but it requires a formal request <https://ant.isi.edu/datasets/requests.html>
* timeline since 1980: <https://latency.global/global-internet-outages-timeline>

Emberly will make a dataset out of this data for general internet outages and where they are:

* General internet outages since 2022: <https://blackoutmap.net/incidents>

## Creating the Internet Outage Scraper Dataset

Run the internet_outage_scraper.ipynb to create the dataset.
The dataset that was created using the scraper can be found in the data folder which will be pushed to github.
It's called internet_outages.csv.
This dataset was created using all the data from January 2022 - November 2026 on this website: 
<https://blackoutmap.net/incidents?m=2026-11>.

## Things to look at in analysis:

* what countries have the most outages?
* frequency of severity level of outages?
* scatterplot of outages over time
* linear regression to see how frequency of outages has changed over time and what factors influence that
* severity vs length of outages and see if there's any correlation (blend datasets for that)
* mostly just focus on descriptive statistics rather than modeling to look at interesting things that we notice with outages

* combine two into dataframe
* focus on visualization
