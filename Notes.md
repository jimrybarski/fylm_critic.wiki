  * Don't have the machine learning thing just record coordinates of features. also record confidence, and with that you can use a Markov chain to deduce actual feature locations over time.
  * rename landmark to feature
  * save registration/rotation
  * load registration/rotation
  * rotation calculation
  * parse legacy location data
  * make movie objects
    * containers for FOV, channel(s), catch tube locations, annotations (words/numbers to appear on image and where), frames
  * MovieWriter
    * takes list of Movies
    * Takes ImageStack
    * Iterates over images
    * Makes frame for each Movie
    * Use MovieFrame object for that
    * Save frame to disk
    * Create AVI when all done
    * Cleanup files
