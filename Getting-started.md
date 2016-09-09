# Circle Neural Network 4 Java/Json
## What is **cnn4j**
It is a framework for very fast deployment of neural networks using deeplearning4j. You can easyly build a neural network for regression models within 10 lines of code. It provides a simple command line interface which lets you controll the network. The framwork is built for json data: You can provide a single file or a whole directory of chunks to train/evaluate the network with. It provides a simple flag to start dl4j's web-ui. 
**This framework is not done by any professional machine learning engineer but two students. We would be happy if you will help us on any mistake we made**

## Setting up
Download the newest .jar realease and import as library in your ide. Maven support might come with beta version. 
You can contact us via sellmair (at) outlook . de for any help. 

## Usage
Currently the Framework has a very simple concept: You have json data containing input variables and output variables in an array. A simple example of data descriping a sum would be:




    [
      {
        "first_input": 300,
        "seocind_input": 105,
        "output": 405
      },
      {
        "first_input": 200,
        "seocind_input": 44,
        "output": 244
      }
    ]



You have to provide a `ParamProvider `to tell the framework in which data you are interested in.

In this example a param provider would look like this:


'''java
    package com.circle_technologies.cnn4j.example;

    import com.circle_technologies.cnn4j.predictive.network.Params; 
    import com.circle_technologies.cnn4j.predictive.network.SimpleParams;
    import com.circle_technologies.cnn4j.predictive.provider.ParamProvider;

    /**
     * Created by Sellm on 09.09.2016.
     * Circle Technologies
     */
    @SuppressWarnings("WeakerAccess")
    public class RegressionParamProvider implements ParamProvider {
        @Override
        public Params provideParams() {
            return new SimpleParams(new String[]{"first_input", "second_input"}, new String[]{"output"});
        }
    }
'''



'''java
package com.circle_technologies.cnn4j.example;

import com.circle_technologies.cnn4j.predictive.network.Params;
import com.circle_technologies.cnn4j.predictive.network.SimpleParams;
import com.circle_technologies.cnn4j.predictive.provider.ParamProvider;

/**
 * Created by Sellm on 09.09.2016.
 * Circle Technologies
 */
@SuppressWarnings("WeakerAccess")
public class RegressionParamProvider implements ParamProvider {
    @Override
    public Params provideParams() {
        return new SimpleParams(new String[]{"first_input", "second_input"}, new String[]{"output"});
    }
}
'''
