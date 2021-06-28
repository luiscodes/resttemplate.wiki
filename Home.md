# Getting a list in using RestTemplate




public List<Post> getAllPosts() {

        Post [] postArray = restUtils.getRestTemplate()
                           .getForObject(baseUrl, Post[].class);

        return Arrays.asList(postArray);
    }