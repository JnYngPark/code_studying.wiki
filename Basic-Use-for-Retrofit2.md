# **Retrofit2**
## GooglePlaceService.java

This interface helps building retrofit objects that requests to web-service.

    public interface GooglePlaceService {
        @GET("maps/api/place/nearbysearch/json")
        Call<Example> getNearbyPlaces(
                @QueryMap Map<String, String> options
        );
        public static final Retrofit retrofit = new Retrofit.Builder()
                .baseUrl("https://maps.googleapis.com/")
                .addConverterFactory(GsonConverterFactory.create())
                .build();

    }
## NetworkCall.java
    class NetworkCall extends AsyncTask<Call, Void, Response<Example>> {
        public AsyncResponse delegate = null;
        @Override
        protected Response<Example> doInBackground(Call... params){
            try {
                Call<Example> call = params[0];
                Response<Example> response = call.execute();
                return response;
            } catch (Exception e){
                e.notify();
            }
            return null;
        }
        @Override
        protected void onPostExecute(Response<Example> response){
            delegate.processFinish(response);
        }
    }
## AsyncTask.java
    package com.example.leo.studyapi;

    import com.androidtutorialpoint.googlemapsretrofit.POJO.Example;

    import retrofit2.Response;

    /**
    * Created by leo on 2017-07-17.
    */

    public interface AsyncResponse {
        void processFinish(Response<Example> res);
    }
## MainActivity.java


    public class MainActivity extends FragmentActivity implements OnMapReadyCallback, AsyncResponse{

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_maps);

            // ...
            // This is an example that retrofit calls with button object. 

        Button.OnClickListener mClickListener = new View.OnClickListener(){
            public void onClick(View v){
                switch(v.getId()) {
                    case R.id.btn_ok:
                        Map<String, String> d = new HashMap<String, String>();
                        d.put("location", "37.5589679,126.937096");
                        d.put("radius", "500");
                        d.put("type", "cafe");
                        d.put("key", "YOUR_API_KEY");

                        GooglePlaceService googlePlaceService = GooglePlaceService.retrofit.create(GooglePlaceService.class);
                        final Call<Example> call = googlePlaceService.getNearbyPlaces(d);
                        NetworkCall n = new NetworkCall();
                        n.delegate = MapsActivity.this;
                        n.execute(call);
                }
            }
        };

        @Override
        public void processFinish(Response<Example> response){
            //Here you will receive the result fired from async class
            //of onPostExecute(result) method.
            try{
                // Do what you want to with response
                }
            } catch (Exception e){
                Log.e("My App", "Could not parse malformed JSON: \"" + response.body().toString() + "\"");
            }

        }
    }
