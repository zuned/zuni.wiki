<pre>
private RestTemplate getRestTemplate() {
		HttpComponentsClientHttpRequestFactory httpClientFactory = new HttpComponentsClientHttpRequestFactory();
		RestTemplate restTemplate = null;
		try {
			SSLContext sslContext = SSLContexts.custom()
					.loadTrustMaterial(null, new TrustSelfSignedStrategy())
					.build();
			SSLConnectionSocketFactory sslsf = new SSLConnectionSocketFactory(
					sslContext, new HostnameVerifier() {
						@Override
						public boolean verify(String hostname,
								SSLSession session) {
							return true;
						}

					});
			httpClientFactory.setHttpClient(HttpClients.custom()
					.setSSLSocketFactory(sslsf).build());
		} catch (Exception e1) {
			e1.printStackTrace();
		}

		restTemplate = new RestTemplate(httpClientFactory);
		restTemplate.getMessageConverters().add(
				new MappingJackson2HttpMessageConverter());
		restTemplate.getMessageConverters().add(
				new StringHttpMessageConverter());
		return restTemplate;

	}
</pre>