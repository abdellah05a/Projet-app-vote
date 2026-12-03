<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { createUserWithEmailAndPassword, onAuthStateChanged, signInWithEmailAndPassword, signOut } from 'firebase/auth'
import { collection, collectionGroup, doc, increment, onSnapshot, orderBy, query, runTransaction, serverTimestamp, where } from 'firebase/firestore'
import { auth, db } from './firebase'

const user = ref(null)
const loading = ref(true)
const isRegistering = ref(false)
const email = ref('')
const password = ref('')
const authError = ref('')
const actionError = ref('')
const submitting = ref(false)
const events = ref([])
const votes = ref([])
let stopEvents
let stopVotes

const universityDomain = (import.meta.env.VITE_UNIVERSITY_DOMAIN || 'um6p.ma').toLowerCase()
const voteByEvent = computed(() => Object.fromEntries(votes.value.map(vote => [vote.eventId, vote.vote])))

function isUniversityEmail(value) {
  return value.trim().toLowerCase().endsWith(`@${universityDomain}`)
}

function eventDate(date) {
  if (!date) return 'Date à confirmer'
  const value = date.toDate ? date.toDate() : new Date(date)
  return new Intl.DateTimeFormat('fr-MA', { dateStyle: 'long', timeStyle: 'short' }).format(value)
}

async function submitAuth() {
  authError.value = ''
  const normalizedEmail = email.value.trim().toLowerCase()
  if (!isUniversityEmail(normalizedEmail)) {
    authError.value = `Utilisez votre adresse universitaire @${universityDomain}.`
    return
  }
  submitting.value = true
  try {
    if (isRegistering.value) await createUserWithEmailAndPassword(auth, normalizedEmail, password.value)
    else await signInWithEmailAndPassword(auth, normalizedEmail, password.value)
  } catch (error) {
    const messages = {
      'auth/email-already-in-use': 'Cette adresse possède déjà un compte.',
      'auth/invalid-credential': 'E-mail ou mot de passe incorrect.',
      'auth/weak-password': 'Le mot de passe doit contenir au moins 6 caractères.',
      'auth/invalid-email': 'Adresse e-mail invalide.'
    }
    authError.value = messages[error.code] || 'Une erreur est survenue. Réessayez.'
  } finally {
    submitting.value = false
  }
}

async function vote(event, choice) {
  if (!user.value || voteByEvent.value[event.id]) return
  actionError.value = ''
  const voteRef = doc(db, 'events', event.id, 'votes', user.value.uid)
  const eventRef = doc(db, 'events', event.id)
  try {
    // Transaction : vérifie l'unicité et incrémente le compteur de manière atomique.
    await runTransaction(db, async transaction => {
      const existingVote = await transaction.get(voteRef)
      if (existingVote.exists()) throw new Error('already-voted')
      transaction.set(voteRef, {
        eventId: event.id,
        userId: user.value.uid,
        vote: choice,
        createdAt: serverTimestamp()
      })
      transaction.update(eventRef, choice === 'yes'
        ? { yesVotes: increment(1), updatedAt: serverTimestamp() }
        : { noVotes: increment(1), updatedAt: serverTimestamp() })
    })
  } catch (error) {
    actionError.value = error.message === 'already-voted'
      ? 'Vous avez déjà voté pour cet événement.'
      : 'Vote non enregistré. Vérifiez votre connexion et les règles Firestore.'
  }
}

function watchData() {
  stopEvents?.()
  stopVotes?.()
  stopEvents = onSnapshot(query(collection(db, 'events'), orderBy('date', 'asc')), snapshot => {
    events.value = snapshot.docs.map(item => ({ id: item.id, ...item.data() }))
  }, () => { actionError.value = 'Impossible de charger les événements.' })
  stopVotes = onSnapshot(query(collectionGroup(db, 'votes'), where('userId', '==', user.value.uid)), snapshot => {
    votes.value = snapshot.docs.map(item => item.data())
  })
}

onMounted(() => onAuthStateChanged(auth, account => {
  user.value = account
  loading.value = false
  if (account) watchData()
  else { stopEvents?.(); stopVotes?.(); events.value = []; votes.value = [] }
}))
onUnmounted(() => { stopEvents?.(); stopVotes?.() })
</script>

<template>
  <main class="page-shell">
    <section v-if="loading" class="card center">Chargement…</section>

    <section v-else-if="!user" class="auth-card card">
      <span class="eyebrow">UM6P STUDENT LIFE</span>
      <h1>Votre voix compte.</h1>
      <p>Connectez-vous pour participer aux décisions et événements du campus.</p>
      <form @submit.prevent="submitAuth">
        <label>E-mail universitaire
          <input v-model="email" type="email" autocomplete="email" placeholder="prenom.nom@um6p.ma" required />
        </label>
        <label>Mot de passe
          <input v-model="password" type="password" autocomplete="current-password" minlength="6" required />
        </label>
        <p v-if="authError" class="error" role="alert">{{ authError }}</p>
        <button :disabled="submitting" type="submit">{{ submitting ? 'Patientez…' : isRegistering ? "S'inscrire" : 'Se connecter' }}</button>
      </form>
      <button class="text-button" type="button" @click="isRegistering = !isRegistering; authError = ''">
        {{ isRegistering ? 'Déjà inscrit ? Se connecter' : 'Nouveau étudiant ? Créer un compte' }}
      </button>
    </section>

    <section v-else>
      <header class="topbar">
        <div><span class="eyebrow">UM6P STUDENT LIFE</span><h1>Événements à voter</h1></div>
        <div class="profile"><span>{{ user.email }}</span><button class="secondary" @click="signOut(auth)">Déconnexion</button></div>
      </header>
      <p v-if="actionError" class="error" role="alert">{{ actionError }}</p>
      <div v-if="events.length" class="events-grid">
        <article v-for="event in events" :key="event.id" class="event-card card">
          <img v-if="event.img" :src="event.img" :alt="event.title" />
          <div class="event-content">
            <p class="date">{{ eventDate(event.date) }}</p>
            <h2>{{ event.title }}</h2>
            <p>{{ event.description }}</p>
            <p v-if="event.isFree === false" class="price">Tarif : {{ event.price }} DH</p>
            <p v-else class="price">Entrée gratuite</p>
            <div class="counts"><span>✓ {{ event.yesVotes || 0 }} Oui</span><span>× {{ event.noVotes || 0 }} Non</span></div>
            <div v-if="voteByEvent[event.id]" class="voted">Votre vote : {{ voteByEvent[event.id] === 'yes' ? 'Oui' : 'Non' }}</div>
            <div v-else class="vote-actions"><button @click="vote(event, 'yes')">Oui, je participe</button><button class="secondary" @click="vote(event, 'no')">Non</button></div>
          </div>
        </article>
      </div>
      <section v-else class="card empty"><h2>Aucun événement pour le moment</h2><p>Ajoutez des documents dans la collection <code>events</code> depuis Firestore.</p></section>
    </section>
  </main>
</template>
