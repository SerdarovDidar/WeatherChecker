<template>
  <div class="weather" :class="weatherClass">
    <div class="container">
      
      <div class="card weather_form">
        <input type="text" class="weather-form_input" v-model="searchQuery" @keyup.enter="weatherSearch" placeholder="Şäheri giriziň">
        <button class="weather-form_btn" @click="weatherSearch">Gözle</button>
      </div>

      <div class="card weather_load" v-if="Ýüklenýär">Ýüklenýär...</div>

      <div class="weather-info" v-show="!error && location && temperature !==0 && description ">


        <div class="card" v-if="error">Ýalňyşlyk ýüze çykdy!</div>

        <div class="weather-info_text">
          <p class="card">{{location}}</p>
          <p class="card">{{temperature}}°C</p>
          <p class="card">{{description}}</p>
        </div>  
      </div>

    </div>

    <div class="weather-bg">
      <div>
        <img class="weather-bg_img bg" src="./assets/bg.jpg" alt="App background">
        <img class="weather-bg_img overcast" src="./assets/overcast.jpg" alt="Overcast background">
        <img class="weather-bg_img cloudy" src="./assets/partly-cloudy.jpg" alt="Cloudy background">
        <img class="weather-bg_img sunny" src="./assets/sunny.jpg" alt="Sunny background">
        <img class="weather-bg_img mist" src="./assets/mist.jpg" alt="Mist background">
        <img class="weather-bg_img clear" src="./assets/clear.jpg" alt="Clear background">
        <img class="weather-bg_img fog" src="./assets/fog.jpg" alt="Fog background">
        <img class="weather-bg_img patchyrainearby" src="./assets/patchyrainnearby.jpg" alt="Rain background">
      </div>
    </div>
  </div>
</template>

<script>
export default{
  data(){
    return{
      location: '',
      temperature: 0,
      description: '',
      loading: false,
      error: false,
      searchQuery:'',
    };
  },
  computed: {
    weatherClass(){
      if (this.description.includes('Sunny')){
        return 'sunny';
      }else if (this.description.includes('Overcast')){
        return 'overcast';
      }else if (this.description.includes('Partly cloudy')){
        return 'cloudy';
      }else if (this.description.includes('Mist')){
      return 'mist';
      }else if (this.description.includes('Clear')){
      return 'clear';
      }else if (this.description.includes('Fog')){
      return 'fog';
      }else if (this.description.includes('Patchy rain nearby')){
      return 'patchyrainnearby';
      }else{
        return ' ' ;
      }
    }
  },

  methods:{
    weatherSearch(){
      this.loading = true,
      this.error = false,
      fetch(`https://api.weatherapi.com/v1/current.json?key=7fff10361f5a4e21aa7110512252211&q=${encodeURIComponent(this.searchQuery)}&aqi=no`)
      .then(response => response.json())
      .then(data =>{
        this.loading=false;
        this.location=data.location.name;
        this.temperature=data.current.temp_c;
        this.description=data.current.condition.text;
        this.resetSearch()
      })
      .catch(error=>{
        this.loading=false,
        this.error=true
        console.log(error)
      })
    },
    resetSearch(){
    },
  }
}
</script>

<!-- https://api.pexels.com/v1/search?query=${searchKeyword}&per_page=1 -->