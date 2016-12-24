Below, the basic workflow for getting from 0 to analyzing sequential audio data will be laid out. If you need more detail on how this all works, please refer to the [Background](https://github.com/austindunn/tf-voice-classifier/wiki/Background) page or to the code itself. 

The process can be broken into three steps:

1. Create and set up audio and spectrogram data.
2. Train a new TensorFlow model.
3. Analyze a longer audio file.

Before beginning (or at least before step 2), you must have the TensorFlow library installed. Instructions on how to do that can be found here: https://www.tensorflow.org/get_started/os_setup. 

Basic usage instructions for each of the programs in this repository can also be found at the top of each script. Now, let's begin.

### Creating data

To create data, you'll have to start with some clean audio clips of each class you're interested in. If you have a recording that can be split into the kinds of clips you want, find a way to cut up the recording as necessary (Audacity is your friend). After this, you may want to downsample your audio file to speed things up (here I used ffmpeg). I used a sample rate of 12032, but any sample rate you would like to use should also work.

Create a directory to house all your sound data. In this directory, create immediate subdirectories named for each of your classes, and put all audio clips for each class in its corresponding directory.

Now, you can run the `create_spectrograms.py` script on this data. To do this, you must specify the following:

* _source_: directory containing all your classes and sound data
* _destination_: directory to house spectrogram data (this directory should be empty)
* _frame size_: indicating the length of each frame to make a spectrogram of (this will also be used as the hop size)
* _height/width_: that each spectrogram should be (this is one number, the image will be square)
* _threshold_: (number) representing the minimum average sample value of a frame to allow it to pass as valid data and made a spectrogram of

Once this is complete, you should be able to open up your destination directory and see training/testing directories, each filled with directories for each of your classes, which in turn will contain a large number of spectrogram .png files.

### Training your neural network

The next step is to set up your model and train it. This step will be fairly simple, all you need to do is call the `train.py` script with the following parameters:

* _source_: this will be the same directory as that specified as your destination directory in the previous step. It will contain all your spectrogram data for each class.
* _train loops_: the number of times to run your train loop (up to a point, more train loops is generally better)
* _samples per loop_: this is actually the number of samples per class per loop - the number of spectrograms to pass to the net for each class in each training loop
* _test loops_: the number of times to run the test loop
* _test samples_: the number of samples per class per test loop to be examined by the net, once its finished training
* _[save path]_: an optional parameter that specifies a file to which you would like to save your trained TensorFlow session to. This function will also create a config file to be used by the classification program.

If you would like to test a (trained and saved) model on a specific set of test data, you can run the `test_model.py` script, specifying

* _model path_: the location of your model 
* _data path_: the location of your test data
* _num test samples_: the number of times you would like the model to make a prediction on a random piece of test data from each class

Each class will be tested separately, and when the program finishes, it will print scores showing how well the model predicted each class, and a confusion dictionary providing more detail on the specific predictions.

### Analyzing audio files sequentially

To do this step, you must have saved a trained model in the Training step so that it can be restored. You'll then call the `analyzer.py` script with the following parameters:

* _model path_: The path to your trained & saved model
* _wav path_: The .wav file to analyze. Make sure that this file is sampled at the same rate as the data used in the first step.
* _frame length_: The length of the frame you used to generate your spectrograms in the first step.
* _threshold_: (number) representing the minimum average sample value of a frame to allow it to pass as valid data and made a spectrogram of (this must match the threshold specified in the initial spectrogram creation step)
* _[logging frequency]_: an optional number parameter specifying how often (in seconds) you want to receive updates on the stats gathered so far (this requires that your sample rate is divisible by the specified frame length)

The program will log the stats for you every 60 seconds by default, assuming your sample rate is divisible by the frame length. It will also log the final stats once the program has finished. Right now, those stats just include information on how long each person talked. Your audio clip must consist only of voices corresponding to one of your classes - any other noise will be interpreted incorrectly, and will clutter the statistics.

Enjoy!