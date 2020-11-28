SimpleBot offers a simulator to run against _collected_ ticker files and is a great way to tailor the software to your trading goals. 

pre-decimated ticker files can be found [here](https://github.com/mr-highball/simplebot-support/tree/master/backtesting-data)

Below are a few screenshots showing how to get started with it,
![](https://github.com/mr-highball/simplebot-support/blob/master/screenshots/getting_started_simulator_1.png)
![](https://github.com/mr-highball/simplebot-support/blob/master/screenshots/getting_started_simulator_2.png)
![](https://github.com/mr-highball/simplebot-support/blob/master/screenshots/getting_started_simulator_3.png)
![](https://github.com/mr-highball/simplebot-support/blob/master/screenshots/getting_started_simulator_4.png)

Here we show how to select a product from the product screen which will "carry over" information such as minimum purchase quantity and trading pair to the simulation screen,
![](https://github.com/mr-highball/simplebot-support/blob/master/screenshots/simulation_choose_a_product.gif)

After running a simulation, a CSV file can be generation which will be useful in tuning your strategy for the profit goals you are after,
![](https://github.com/mr-highball/simplebot-support/blob/master/screenshots/simulation_export_csv.gif)

Upon opening the CSV, you'll notice a few bit fields which can be used to filter only tickers which resulted in a position being open or closed. This can be refined to show just buys (opens) or just sells (closes),
![](https://github.com/mr-highball/simplebot-support/blob/master/screenshots/simulation_reading_csv.gif)