# Price Provider
Can be `STATIC`, `EXPRESSION` OR `JAVA`

* STATIC: Price will be the same for all slots. eg, price: 40 or price: 100

> All slots will be worth whatever price is set to

* EXPRESSION: Price will be evaluated using a mathematical expression. eg, 4x+10

> x is the number of the slot that the price is being calculated for.

> For the expression 4x+6, slot 1 will be 10 since x is 1, slot 2 will be 14 since x is 2, slot 3 will be 18...

* JAVA: For more complex price calculations you can provide a jar file that the plugin will load and use to calculate the
price for a slot. 
> You can also use this if you don't want to manually add price overrides.

> Prices are cached at plugin load time so it should not depend on any external factors and should always produce the same prices.
```YAML
price-provider: 'EXPRESSION'
price: '100x-100'
```

If your price provider is set to JAVA, you will need to add your jar file to `/plugins/BackPackPlus` folder.

You will have to specify the file name and the path to the class extending `PriceProvider`.

eg. If your jar file is named `prices.jar` and the main class is `me.saif.backpackprices.CustomPriceProvider`, you will set it in the config as such

```YAML
jarfile: 'prices.jar'
class: 'me.saif.backpackprices.CustomPriceProvider'
```

# Price Overrides

> These override any price that the price provider above provides to the plugin 

> Format as such  'x': Y

> x will be the slot and Y will be the price
```YAML
overrides:
  '1': 5000
  '10': 10000
  '19': 20000
  '28': 30000
```
> Given the above, slots 1, 10, 19 and 28 will have the custom price assigned to them

# Java Price Provider
In order to create your custom price provider, you will first need to get the dependency from either maven or gradle

https://jitpack.io/#minion325/BackPackPlusPlugin/

## Maven

For maven you can add the following to your pom.xml
```XML
    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>com.github.minion325</groupId>
            <artifactId>BackPackPlusPlugin</artifactId>
            <version>012dd128e1</version>
        </dependency>
    </dependencies>
```

## Gradle
For gradle, add the following to your build.gradle

```GRADLE
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}

	dependencies {
	        implementation 'com.github.minion325:BackPackPlusPlugin:012dd128e1'
	}
```


Once you have the dependencies imported, you can create a class and extend PriceProvider as below

```JAVA
package me.saif.backpackprice;

import me.saif.backpackplus.economy.PriceProvider;

public class CustomPriceProvider extends PriceProvider {

    /**
     *
     * @param slot This is not zero indexed. Slots start at 1
     * @return Price of the slot
     */
    @Override
    public double getPrice(int slot) {
        //return a price
    }

}
```

You can then write your code to generate prices, build your jar and set up the price provider as above.