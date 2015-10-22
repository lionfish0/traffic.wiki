To undo a call to slice (and delete all the new segmented images, etc):

    1. Delete all files from the segemented directory
    2. In the database call:
         UPDATE traffic_tablefiles SET segmented=false;
    and
         DELETE FROM traffic_images;