<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated>
      <q-toolbar>
        <q-btn
          flat
          dense
          round
          icon="menu"
          aria-label="Menu"
        />
        <q-toolbar-title>
          <router-link class="text-white" to="/practice">Quasar App</router-link>
        </q-toolbar-title>
        <q-toolbar-title>
          <ul type="none" class="flex q-gutter-x-lg"> 
            <li><router-link class=" text-white" to="/">Home</router-link></li>
            <li><router-link class=" text-white" to="/about">About Us</router-link></li>
          </ul>
        </q-toolbar-title>
        <div>Quasar v{{ $q.version }}</div>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
</script>

<style scoped>

  a {    
    text-decoration: none;
  };

</style>
