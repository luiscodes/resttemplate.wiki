# Getting a list in using RestTemplate

public List<Post> getAllPosts() {
        Post [] postArray = restUtils.getRestTemplate().getForObject(baseUrl, Post[].class);
        System.out.println(postArray.length);
        return Arrays.asList(postArray);
    }