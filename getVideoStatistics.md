This function is the version optimized for multiple return of values. Example: You have to get the title, views, likes and dislikes of a videos. If you use this function instead of all the other, the page will load much faster.
It returns an array.

##Format
    getVideoStatistics(videoid, title, views, likes, dislikes, comments)

##Example
    $id = getVideoId('https://www.youtube.com/watch?v=y6120QOlsfU');
    $values = getVideoStatistics($id, 1, 1, 1, 0, 0);
    echo 'The video '.$values['title'].' have '.$values['views'].' views';


    