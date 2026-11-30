<template>
  <div class="app-container">
    <!--BARRA SUPERIOR -->
    <nav class="navbar">
      <div class="navbar-content">
        <div class="navbar-logo">
          <h2>CarMeet Club</h2>
        </div>

        <ul class="nav-menu">
          <li>
            <button
              class="nav-btn"
              :class="{ active: currentView === 'inicio' }"
              @click="switchView('inicio')"
            >
              Inicio
            </button>
          </li>
          <li>
            <button
              class="nav-btn"
              :class="{ active: currentView === 'map' }"
              @click="switchView('map')"
            >
              Mapa
            </button>
          </li>
          <li>
            <button
              class="nav-btn"
              :class="{ active: currentView === 'events' }"
              @click="switchView('events')"
            >
              Eventos
            </button>
          </li>
                    <li>
            <button
              class="nav-btn"
              :class="{ active: currentView === 'forum' }"
              @click="switchView('forum')"
            >
              Foro
            </button>
          </li>
          <li>
            <button
              class="nav-btn"
              :class="{ active: currentView === 'routes' }"
              @click="switchView('routes')"
            >
              Rutas
            </button>
          </li>
          <li>
            <div class="profile-group">
              <button class="profile-btn" @click="toggleProfileMenu">
                <template v-if="isLoggedIn && currentUser">
                  <img
                    v-if="currentUser.profileImage && profileImageLoadError !== currentUser.profileImage"
                    :src="profileImageUrl"
                    alt="Foto de perfil"
                    class="profile-avatar"
                    @error="profileImageLoadError = currentUser.profileImage"
                  />
                  <span v-else class="profile-avatar-fallback">
                    {{ currentUser.username?.charAt(0).toUpperCase() }}
                  </span>
                  <span>{{ currentUser.username }}</span>
                </template>
                <span v-else>Iniciar sesión</span>
                <span v-if="isLoggedIn" aria-hidden="true">▼</span>
              </button>
              <div v-if="showProfileMenu" class="submenu">
                <template v-if="isLoggedIn">
                  <button
                    class="submenu-btn"
                    :class="{ active: currentView === 'profile' }"
                    @click="selectOption('profile')"
                  >
                    Mi Perfil
                  </button>
                  <button
                    @click="selectOption('myevents')"
                    class="submenu-btn"
                    :class="{ active: currentView === 'myevents' }"
                  >
                    Mis Eventos
                  </button>
                  <button
                    @click="selectOption('friends')"
                    class="submenu-btn"
                    :class="{ active: currentView === 'friends' }"
                  >
                    Amigos
                  </button>
                  <button
                    v-if="isAdmin"
                    @click="selectOption('admin')"
                    class="submenu-btn admin-menu-item"
                    :class="{ active: currentView === 'admin' }"
                  >
                    Panel Admin
                  </button>
                  <button
                    @click="selectOption('logout')"
                    class="submenu-btn logout-option"
                  >
                    Cerrar sesión
                  </button>
                </template>
                <template v-else>
                  <button @click="selectOption('login')" class="submenu-btn">
                    Iniciar sesión
                  </button>
                  <button @click="selectOption('register')" class="submenu-btn">
                    Registrarse
                  </button>
                </template>
              </div>
            </div>
          </li>
        </ul>
      </div>
    </nav>

    <!--MAIN AREA -->
    <div class="main-content">
      <!-- Vista Inicio -->
      <div v-if="currentView === 'inicio'" class="view-container">
        <InicioView
          @navigate="switchView"
          @select-event="openEventFromInicio"
        />
      </div>

      <div v-if="currentView === 'map'" class="view-container">
        <MapView @open-event="openEventFromMap" />
      </div>

      <div v-if="currentView === 'events'" class="view-container">
        <EventsView
          :initial-event="eventFromMap"
          :current-user="currentUser"
          @events-updated="handleProfileUpdated"
          @create-event="switchView('newEvent')"
          @view-user="openUserProfile"
          @event-chat-joined="onEventChatJoined"
          @event-chat-left="onEventChatLeft"
        />
      </div>

      <div v-if="currentView === 'newEvent'" class="view-container">
        <NewEventView
          v-if="isLoggedIn && currentUser"
          :current-user="currentUser"
          @created="onEventCreated"
          @cancel="switchView('events')"
        />
        <LoginView
          v-else
          @newUser="switchView('newUser')"
          @login="handleLogin"
        />
      </div>

      <div v-if="currentView === 'user'" class="view-container">
        <UserView
          v-if="viewUserId"
          :view-user-id="viewUserId"
          :current-user="currentUser"
          @back="closeUserView"
          @open-own-profile="openOwnProfile"
          @open-private-chat="openPrivateChat"
          @select-event="openEventFromInicio"
        />
      </div>

      <div v-if="currentView === 'admin'" class="view-container">
        <AdminPanelView
          v-if="isLoggedIn && isAdmin && currentUser"
          :admin-id="currentUser.id"
          @view-user="openUserProfile"
          @events-changed="onAdminEventsChanged"
          @select-event="openEventFromInicio"
        />
        <p v-else class="access-denied">Acceso solo para administradores</p>
      </div>

      <div v-if="currentView === 'myevents'" class="view-container">
        <MyEventsView
          v-if="isLoggedIn && currentUser"
          :user-id="currentUser.id"
          @events-updated="handleProfileUpdated"
          @view-user="openUserProfile"
          @select-event="openEventFromInicio"
        />
        <LoginView
          v-else
          @newUser="switchView('newUser')"
          @login="handleLogin"
        />
      </div>

      <div v-if="currentView === 'routes'" class="view-container">
        <RoutesView
          :current-user="currentUser"
          :initial-route-id="routeFromChat && routeFromChat.routeId"
          @create-route="switchView('newRoute')"
        />
      </div>

      <div v-if="currentView === 'newRoute'" class="view-container">
        <NewRoutesView
          v-if="isLoggedIn && currentUser"
          :current-user="currentUser"
          @created="onRouteCreated"
          @cancel="switchView('routes')"
        />
        <LoginView
          v-else
          @newUser="switchView('newUser')"
          @login="handleLogin"
        />
      </div>

      <div v-if="currentView === 'profile'" class="view-container">
        <ProfileView
          v-if="isLoggedIn && currentUser"
          :user-id="currentUser.id"
          @profile-updated="handleProfileUpdated"
          @select-event="openEventFromInicio"
        />
        <LoginView
          v-else
          @newUser="switchView('newUser')"
          @login="handleLogin"
        />
      </div>
      <div v-if="currentView === 'newUser'" class="view-container">
        <newUser
          @back="switchView('profile')"
          @userCreated="switchView('profile')"
        />
      </div>

      <div v-if="currentView === 'forum'" class="view-container">
        <ForumView
          :current-user="currentUser"
          @view-user="openUserProfile"
        />
      </div>

      <div v-if="currentView === 'friends'" class="view-container">
        <FriendsView
          v-if="isLoggedIn && currentUser"
          :user-id="currentUser.id"
          @view-user="openUserProfile"
          @open-private-chat="openPrivateChat"
        />
        <LoginView
          v-else
          @newUser="switchView('newUser')"
          @login="handleLogin"
        />
      </div>
    </div>

    <!--BOTON CHAT-->
    <button
      v-if="isLoggedIn"
      class="chat-button"
      @click="toggleChat"
      :class="{ active: chatOpen }"
      title="Abrir chat"
    >
      <div v-if="!chatOpen" class="chat-icon"></div>
      <span v-else>✕</span>
      <span
        v-if="hasUnreadMessages && !chatOpen"
        class="notification-redcircle"
      ></span>
    </button>

      <div v-if="isLoggedIn && chatOpen" class="chat-panel">
      <aside class="chat-sidebar">
        <div class="sidebar-header">
          <span>Chats</span>
          <button type="button" class="sidebar-close" @click="toggleChat">
            ✕
          </button>
        </div>
        <ul class="chat-list">
          <li v-for="conv in sortedChats" :key="conv.key">
            <button
              type="button"
              class="chat-list-item"
              :class="{ active: conv.isActive }"
              @click="conv.onSelect()"
            >
              <span class="chat-avatar" :class="conv.avatarClass">
                <img
                  v-if="conv.avatarImage"
                  :src="conv.avatarImage"
                  alt=""
                  class="chat-avatar-img"
                />
                <span v-else>{{ conv.avatar }}</span>
              </span>
              <span class="chat-list-info">
                <span class="chat-list-name">{{ conv.name }}</span>
                <span class="chat-list-preview">{{ conv.typeLabel }}</span>
              </span>
              <span
                v-if="conv.hasUnread"
                class="chat-notification-dot"
              ></span>
            </button>
          </li>
        </ul>
      </aside>

      <section class="chat-conversation">
        <header class="conversation-header">
          <h3>{{ activeChatTitle }}</h3>
        </header>

        <div v-if="!conversationId" class="no-chat-selected">
          <p>Selecciona un chat de la lista</p>
        </div>

        <template v-else>
          <div class="chat-messages" ref="chatMessages">
          <div
              v-for="msg in messages"
              :key="msg.id"
              class="message"
              :class="msg.type"
            >
              <img
                v-if="msg.senderImage"
                :src="msg.senderImage"
                alt=""
                class="message-avatar"
                @click="openUserProfile(msg.senderId)"
              />
              <div v-else class="message-avatar message-avatar-placeholder" @click="openUserProfile(msg.senderId)">
                {{ msg.senderName.charAt(0).toUpperCase() }}
              </div>
              <div class="message-content">
                <button
                  v-if="msg.type === 'me' && msg.senderId"
                  type="button"
                  class="message-sender profile-link-chat"
                  @click="openUserProfile(msg.senderId)"
                >
                  {{ msg.senderName }}
                </button>


<!--SHOW DA THINGI-->
                <div v-if="msg.isEventShare" class="shared-event-card" @click="openSharedEvent(msg.eventData)">
                  <div class="shared-event-image-container">
                    <img :src="msg.eventData.image" class="shared-event-image" alt="Poster" />
                  </div>
                  <div class="shared-event-details">
                    <h5>{{ msg.eventData.title }}</h5>
                    <p class="shared-event-date">{{ msg.eventData.date }}</p>
                    <p v-if="msg.eventData.distance" class="shared-event-distance">{{ msg.eventData.distance }}</p>
                    <p v-if="msg.eventData.location" class="shared-event-location">{{ msg.eventData.location }}</p>
                  </div>
                </div>
                <div v-else-if="msg.isRouteShare" class="shared-route-card">
                  <div class="shared-route-details">
                    <h5>{{ msg.routeData.title }}</h5>
                    <p>Ruta compartida en CarMeet Club</p>
                    <button
                      type="button"
                      class="shared-route-open"
                      @click="openSharedRoute(msg.routeData)"
                    >
                      Abrir ruta
                    </button>
                  </div>
                </div>
                <p v-else>{{ msg.text }}</p>
                <span class="message-time">{{
                  new Date(msg.sentAt).toLocaleTimeString()
                }}</span>
              </div>
            </div>
          </div>
          <div class="chat-input">
            <input
              v-model="messageInput"
              type="text"
              placeholder="Escribe un mensaje..."
              @keyup.enter="sendMessage"
            />
            <button type="button" @click="sendMessage">Enviar</button>
          </div>
        </template>
      </section>
    </div>
  </div>
</template>

<script>
import "mapbox-gl/dist/mapbox-gl.css";
import InicioView from "./inicio.vue";
import MapView from "./map.vue";
import EventsView from "./events.vue";
import RoutesView from "./routesMap.vue";
import NewRoutesView from "./newRoutes.vue";
import LoginView from "./login-view.vue";
import ProfileView from "./profile.vue";
import MyEventsView from "./myEvents.vue";
import NewEventView from "./newEvent.vue";
import newUser from "./newUser.vue";
import UserView from "./user.vue";
import AdminPanelView from "./adminPanel.vue";
import FriendsView from "./friends.vue";
import ForumView from "./forum.vue";
import {
  apiFetch,
  apiJson,
  isAdminRole,
  resolveImageUrl,
} from "../utils/api.js";
import { io } from "socket.io-client";
const socket = io("http://localhost:5000");
export default {
  name: "main-view",
  components: {
    InicioView,
    MapView,
    EventsView,
    RoutesView,
    NewRoutesView,
    LoginView,
    ProfileView,
    MyEventsView,
    NewEventView,
    newUser,
    UserView,
    AdminPanelView,
    FriendsView,
    ForumView,
  },
  emits: ["view-user"],
  computed: {
    profileImageUrl() {
      return resolveImageUrl(this.currentUser?.profileImage);
    },
    isAdmin() {
      return isAdminRole(this.currentUser?.role);
    },
    isGroupActive() {
      return (
        !!this.groupConversationId &&
        String(this.conversationId) === String(this.groupConversationId)
      );
    },
    activeChatTitle() {
      if (this.isGroupActive) return "Chat grupal";
      if (this.eventChatActive) return this.eventChatActive.title || "Chat del evento";
      if (this.privateChatFriend) return this.privateChatFriend.username;
      return "Mensajes";
    },
    sortedChats() {
      const chats = [];

      //GROUPCHAT
      if (this.groupConversationId) {
        chats.push({
          key: "group",
          conversationId: this.groupConversationId,
          name: "Chat grupal",
          avatar: "G",
          avatarClass: "group-avatar",
          typeLabel: "Todos los usuarios",
          isActive: this.isGroupActive,
          lastMessageAt: this.groupLastMsgAt,
          hasUnread: this.chatUnread["group"] === true,
          onSelect: () => this.selectGroupChat(),
        });
      }

      //PRIVATE CHATS
      for (const friend of this.privateFriendsList) {
        const convId = this.privateConvIds[friend.id];
        chats.push({
          key: "private-" + friend.id,
          conversationId: convId,
          name: friend.username,
          avatar: friend.username.charAt(0).toUpperCase(),
          avatarImage: resolveImageUrl(friend.profileImage),
          avatarClass: "",
          typeLabel: "Privado",
          isActive: this.privateChatFriend?.id === friend.id,
          lastMessageAt: this.privateLastMsgAt[friend.id] || 0,
          hasUnread: this.chatUnread["private-" + friend.id] === true,
          onSelect: () => this.startPrivateChatWith(friend),
        });
      }

      //EVENT CHAT
      for (const ev of this.eventConversations) {
        chats.push({
          key: "event-" + ev.conversationId,
          conversationId: ev.conversationId,
          name: ev.title || "Chat del evento",
          avatar: "E",
          avatarImage: resolveImageUrl(ev.image),
          avatarClass: "event-chat-avatar",
          typeLabel: "Chat del evento",
          isActive: this.eventChatActive?.conversationId === ev.conversationId,
          lastMessageAt: ev.lastMessage?.sentAt ? new Date(ev.lastMessage.sentAt).getTime() : 0,
          hasUnread: this.chatUnread["event-" + ev.conversationId] === true,
          onSelect: () => this.selectEventChat(ev),
        });
      }

      //SORT TEST
      chats.sort((a, b) => (b.lastMessageAt || 0) - (a.lastMessageAt || 0));
      return chats;
    },
  },
  data() {
    return {
      currentView: "inicio",
      isLoggedIn: false,
      currentUser: null,
      profileImageLoadError: "",
      chatOpen: false,
      chatMode: "group",
      messages: [],
      messageInput: "",
      conversationId: null,
      groupConversationId: null,
      privateChatFriend: null,
      privateFriendsList: [],
      eventConversations: [],
      eventChatActive: null,
      showProfileMenu: false,
      eventFromMap: null,
      routeFromChat: null,
      viewUserId: null,
      returnViewAfterUser: "inicio",
      hasUnreadMessages: false,
      chatUnread: {},
      chatSeen: {},
      groupLastMsgAt: 0,
      privateConvIds: {},
      privateLastMsgAt: {},
    };
  },
  watch: {
    messages: {
      handler() {
        this.scrollToBottom();
      },
      deep: true,
    },
    chatOpen(isOpen) {
      if (isOpen) {
        this.scrollToBottom();
      }
    },
    conversationId() {
      this.scrollToBottom();
    },
  },
  mounted() {
    const savedLoginState = localStorage.getItem("isLoggedIn");
    const savedUser = localStorage.getItem("user");
    socket.on("new-message", (msg) => {
      const msgConvId = String(
        msg.conversationId?._id || msg.conversationId || "",
      );

      let convKey = this.determineChatKey(msgConvId);

      //ERRORFIX TEST
      if (!convKey && msgConvId) {
        const msgSenderId = msg.senderId?._id;
        if (msgSenderId) {
          const friend = this.privateFriendsList.find(
            (f) => String(f.id) === String(msgSenderId),
          );
          if (friend) {
            this.privateConvIds = {
              ...this.privateConvIds,
              [friend.id]: msgConvId,
            };
            convKey = "private-" + friend.id;
          }
        }
      }

      const msgTime = new Date(msg.sentAt || Date.now()).getTime();
      if (convKey === "group") {
        this.groupLastMsgAt = Math.max(this.groupLastMsgAt, msgTime);
      } else if (convKey && convKey.startsWith("private-")) {
        const friendId = convKey.replace("private-", "");
        this.privateLastMsgAt = { ...this.privateLastMsgAt, [friendId]: Math.max(this.privateLastMsgAt[friendId] || 0, msgTime) };
      }

      if (!this.chatOpen) {
        this.hasUnreadMessages = true;
      }
      if (convKey) {
        const isActive = this.conversationId && msgConvId === String(this.conversationId);
        if (!isActive || !this.chatOpen) {
          this.chatUnread = { ...this.chatUnread, [convKey]: true };
        }
      }

      if (this.conversationId && msgConvId !== String(this.conversationId)) {
        return;
      }

      const exists = this.messages.some((m) => m.id === msg._id);
      if (exists) return;

      this.messages.push(this.processMessage(msg));
    });

    if (
      savedLoginState === "true" &&
      savedUser &&
      localStorage.getItem("authToken")
    ) {
      this.restoreSession();
    } else {
      localStorage.removeItem("user");
      localStorage.removeItem("isLoggedIn");
      localStorage.removeItem("authToken");
    }
  },

  methods: {
    onEventChatJoined({ eventId, openChat }) {
      this.loadEventConversations();
      if (openChat) {
//Find chat
        setTimeout(() => {
          const found = this.eventConversations.find(
            (ec) => String(ec.eventId) === String(eventId)
          );
          if (found) {
            this.chatOpen = true;
            this.selectEventChat(found);
          } else {
//loaddd
            this.loadEventConversations().then(() => {
              const retry = this.eventConversations.find(
                (ec) => String(ec.eventId) === String(eventId)
              );
              if (retry) {
                this.chatOpen = true;
                this.selectEventChat(retry);
              }
            });
          }
        }, 500);
      }
    },
    onEventChatLeft({ eventId }) {
//removo da envtovo 
      if (this.eventChatActive && String(this.eventChatActive.eventId) === String(eventId)) {
        this.eventChatActive = null;
        this.conversationId = null;
        this.messages = [];
        this.selectGroupChat();
      }
      this.loadEventConversations();
    },
    scrollToBottom() {
      this.$nextTick(() => {
        requestAnimationFrame(() => {
          const container = this.$refs.chatMessages;
          if (container) {
            container.scrollTop = container.scrollHeight;
          }
        });
      });
    },
    switchView(viewName) {
      this.currentView = viewName;
      if (viewName !== "events") {
        this.eventFromMap = null;
      }
      if (viewName !== "routes") {
        this.routeFromChat = null;
      }
      if (viewName !== "user") {
        this.viewUserId = null;
      }
    },

    openUserProfile(userId) {
      if (!userId) return;
      const id = String(userId);
      if (this.currentView !== "user") {
        this.returnViewAfterUser = this.currentView;
      }
      this.viewUserId = id;
      this.currentView = "user";
      this.showProfileMenu = false;
    },

    closeUserView() {
      const back = this.returnViewAfterUser || "inicio";
      this.viewUserId = null;
      this.switchView(back);
    },

    openOwnProfile() {
      this.viewUserId = null;
      this.switchView("profile");
    },

    onAdminEventsChanged() {
      //test refrescar datos
    },

    openSharedEvent(eventData) {
      this.chatOpen = false;
      this.eventFromMap = { 
        id: eventData.eventId,
        _id: eventData.eventId,
        title: eventData.title,
        image: eventData.image ? eventData.image.replace('http://localhost:5000', '') : null,
        start: eventData.date,
      };
      this.currentView = "events";
    },

    openSharedRoute(routeData) {
      this.chatOpen = false;
      this.routeFromChat = null;
      this.$nextTick(() => {
        this.routeFromChat = routeData;
        this.currentView = "routes";
      });
    },

    openEventFromMap(event) {
      this.eventFromMap = event;
      this.currentView = "events";
    },

    openEventFromInicio(event) {
      this.eventFromMap = event;
      this.currentView = "events";
    },

    onEventCreated() {
      this.switchView("events");
    },
    onRouteCreated() {
      this.switchView("routes");
    },
    handleLogin(user) {
      this.isLoggedIn = user.status === true;
      this.currentUser = user;
      localStorage.setItem("user", JSON.stringify(user));
      localStorage.setItem("isLoggedIn", "true");

      this.loadGroupConversation();
      this.switchView("inicio");
    },

    async restoreSession() {
      try {
        const user = await apiJson("/auth/me");
        this.handleLogin(user);
      } catch (error) {
        console.error("Error restaurando la sesión:", error);
        this.isLoggedIn = false;
        this.currentUser = null;
        localStorage.removeItem("user");
        localStorage.removeItem("isLoggedIn");
        localStorage.removeItem("authToken");
      }
    },

    async refreshCurrentUserFromServer(userId) {
      try {
        const res = await apiFetch(`/users/${userId}`);
        if (!res.ok) return;
        const data = await res.json();
        this.currentUser = {
          id: data.id,
          username: data.username,
          email: data.email,
          role: data.role,
          location: data.location,
          profileImage: data.profileImage,
          bio: data.bio,
          status: data.status,
        };
        localStorage.setItem("user", JSON.stringify(this.currentUser));
        if (this.isLoggedIn) {
          this.loadGroupConversation();
        }
      } catch (e) {
        console.error("Error refrescando usuario:", e);
      }
    },

    handleProfileUpdated(user) {
      this.currentUser = {
        id: user.id,
        username: user.username,
        email: user.email,
        role: user.role,
        location: user.location,
        profileImage: user.profileImage,
        bio: user.bio,
        status: user.status,
      };
      localStorage.setItem("user", JSON.stringify(this.currentUser));
      this.loadPrivateFriendsList();
    },
    loadGroupConversation() {
      fetch("http://localhost:5000/conversations/group")
        .then((res) => res.json())
        .then((conversation) => {
          this.groupConversationId = conversation._id;
          if (this.chatMode === "group" || !this.conversationId) {
            this.conversationId = conversation._id;
            this.chatMode = "group";
            this.privateChatFriend = null;
          }
          socket.emit("join-group-chat", this.currentUser.id);
          return fetch(
            `http://localhost:5000/conversations/${conversation._id}/add-participant`,
            {
              method: "POST",
              headers: { "Content-Type": "application/json" },
              body: JSON.stringify({ userId: this.currentUser.id }),
            },
          );
        })
        .then((res) => res.json())
        .then(() => {
          if (this.isGroupActive || !this.conversationId) {
            this.loadMessages();
          }
        })
        .catch((error) => console.error("Error cargando conversación:", error));

      this.loadPrivateFriendsList();
      this.loadEventConversations();
    },

    async loadPrivateFriendsList() {
      if (!this.currentUser?.id) return;
      try {
        this.privateFriendsList = await apiJson(
          `/users/${this.currentUser.id}/friends`,
        );
      } catch (e) {
        console.error(e);
        this.privateFriendsList = [];
      }
    },

    determineChatKey(convId) {
      if (!convId) return null;
      const strId = String(convId);
      if (this.groupConversationId && strId === String(this.groupConversationId)) return "group";
      for (const ev of this.eventConversations) {
        if (strId === String(ev.conversationId)) return "event-" + ev.conversationId;
      }
      for (const friend of this.privateFriendsList) {
        const fId = this.privateConvIds[friend.id];
        if (fId && strId === String(fId)) return "private-" + friend.id;
      }
      return null;
    },

    selectGroupChat() {
      this.chatMode = "group";
      this.privateChatFriend = null;
      this.eventChatActive = null;
      if (
        this.conversationId &&
        this.groupConversationId &&
        String(this.conversationId) !== String(this.groupConversationId)
      ) {
        socket.emit("leave-private-chat", {
          conversationId: this.conversationId,
        });
        socket.emit("leave-event-chat", {
          conversationId: this.conversationId,
        });
      }
      if (this.groupConversationId) {
        this.conversationId = this.groupConversationId;
        this.chatUnread = { ...this.chatUnread, group: false };
        this.loadMessages();
      } else {
        this.loadGroupConversation();
      }
    },

    async loadEventConversations() {
      if (!this.currentUser?.id) return;
      try {
        this.eventConversations = await apiJson(
          `/users/${this.currentUser.id}/conversations/event`,
        );
      } catch (e) {
        console.error(e);
        this.eventConversations = [];
      }
    },

    async selectEventChat(eventConv) {
      this.chatMode = "event";
      this.privateChatFriend = null;
      this.eventChatActive = eventConv;

      if (this.conversationId && this.conversationId !== eventConv.conversationId) {
        socket.emit("leave-private-chat", {
          conversationId: this.conversationId,
        });
        socket.emit("leave-event-chat", {
          conversationId: this.conversationId,
        });
      }

      this.conversationId = eventConv.conversationId;
      this.chatUnread = { ...this.chatUnread, ["event-" + eventConv.conversationId]: false };
      socket.emit("join-event-chat", { conversationId: eventConv.conversationId });
      this.loadMessages();
    },

    async startPrivateChatWith(friend) {
      await this.openPrivateChat({
        otherUser: friend,
      });
    },

    async openPrivateChat({ conversationId, otherUser }) {
      if (!this.currentUser?.id || !otherUser?.id) return;

      this.chatOpen = true;
      this.chatMode = "private";

      try {
        let convId = conversationId;
        if (!convId) {
          const data = await apiJson(
            `/users/${this.currentUser.id}/conversations/private`,
            {
              method: "POST",
              headers: { "Content-Type": "application/json" },
              body: JSON.stringify({ friendId: otherUser.id }),
            },
          );
          convId = data.conversationId;
        }

        //store id of converationnne
        this.privateConvIds = { ...this.privateConvIds, [otherUser.id]: convId };

        if (this.conversationId && this.conversationId !== convId) {
          socket.emit("leave-private-chat", {
            conversationId: this.conversationId,
          });
        }

        this.conversationId = convId;
        this.privateChatFriend = otherUser;
        this.chatUnread = { ...this.chatUnread, ["private-" + otherUser.id]: false };
        socket.emit("join-private-chat", { conversationId: convId });
        this.loadMessages();
      } catch (error) {
        console.error(error);
      }
    },
    toggleProfileMenu() {
      this.showProfileMenu = !this.showProfileMenu;
    },
    selectOption(option) {
      this.showProfileMenu = false;
      switch (option) {
        case "profile":
          this.switchView("profile");
          break;
        case "myevents":
          this.switchView("myevents");
          break;
        case "friends":
          this.switchView("friends");
          break;
        case "admin":
          this.switchView("admin");
          break;
        case "logout":
          this.logout();
          break;
        case "login":
          this.switchView("profile");
          break;
        case "register":
          this.switchView("newUser");
          break;
        default:
          break;
      }
    },
    parseEventShare(messageText) {
      if (!messageText || !messageText.startsWith('[EVENT_SHARE]')) return null;
      const payload = messageText.replace('[EVENT_SHARE]', '');
      const parts = payload.split('||');
      if (parts.length < 3) return null;
      return {
        eventId: parts[0],
        title: parts[1],
        image: parts[2],
        date: parts[3] || '',
        distance: parts[4] || '',
        location: parts[5] || '',
      };
    },

    parseRouteShare(messageText) {
      if (!messageText || !messageText.startsWith("[ROUTE_SHARE]")) return null;
      try {
        const routeData = JSON.parse(messageText.slice("[ROUTE_SHARE]".length));
        if (!routeData.routeId || !routeData.title) return null;
        return routeData;
      } catch (error) {
        console.error("Error parsing shared route:", error);
        return null;
      }
    },

    processMessage(msg) {
      const eventData = this.parseEventShare(msg.text);
      const routeData = this.parseRouteShare(msg.text);
      return {
        id: msg._id,
        text: msg.text,
        senderId: msg.senderId._id,
        senderName: msg.senderId.username,
        senderImage: resolveImageUrl(msg.senderId.profileImage),
        type: msg.senderId._id === this.currentUser.id ? "user" : "bot",
        sentAt: msg.sentAt,
        isEventShare: !!eventData,
        eventData: eventData,
        isRouteShare: !!routeData,
        routeData,
      };
    },

    loadMessages() {
      if (!this.conversationId) return;

      fetch(
        `http://localhost:5000/conversations/${this.conversationId}/messages`,
      )
        .then((res) => res.json())
        .then((messages) => {
          this.messages = messages.map((msg) => this.processMessage(msg));

//SCROLL ABAJO
          this.$nextTick(() => {
            this.scrollToBottom();
          });
        })
        .catch((error) => console.error("Error cargando mensajes:", error));
    },
    logout() {
      apiJson("/logout", { method: "POST" }).catch((error) =>
        console.error("Error en logout:", error),
      );

      //Clean
      this.isLoggedIn = false;
      this.currentUser = null;
      this.chatOpen = false;
      this.chatMode = "group";
      this.messages = [];
      this.conversationId = null;
      this.groupConversationId = null;
      this.privateChatFriend = null;
      this.privateFriendsList = [];
      this.messageInput = "";
      localStorage.removeItem("user");
      localStorage.removeItem("isLoggedIn");
      localStorage.removeItem("authToken");
      this.switchView("profile");
    },
    toggleChat() {
      this.chatOpen = !this.chatOpen;
      if (this.chatOpen) {
        this.hasUnreadMessages = false;
      }

      if (this.chatOpen && !this.conversationId) {
        this.selectGroupChat();
      } else if (this.chatOpen) {
        this.scrollToBottom();
      }
    },
    sendMessage() {
      if (this.messageInput.trim() === "" || !this.conversationId) return;

      const messageText = this.messageInput;

//Message to server
      fetch("http://localhost:5000/messages", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          conversationId: this.conversationId,
          senderId: this.currentUser.id,
          text: messageText,
        }),
      })
        .then((res) => res.json())
        .then(() => {
          this.messageInput = "";
          this.scrollToBottom();
        })
        .catch((error) => {
          console.error("Error enviando mensaje:", error);
          this.messageInput = messageText;
        });
    },
  },
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

 .app-container {
  display: flex;
  flex-direction: column;
  width: 100%;
 background-image: url("http://localhost:5000/event-images/rrreflection.svg");
 background-blend-mode: exclusion;
    background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  /* background: linear-gradient(135deg, rgba(10, 10, 20, 1), rgba(20, 20, 40, 1)); */
  -webkit-app-region: drag;
  /*background-image: url("@/assets/newbackground.svg");*/
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  padding: 0.5rem 1rem;
  background: rgba(100, 200, 255, 0.1);
  border-radius: 0.6rem;
  border: 1px solid rgba(100, 200, 255, 0.3);
}

.user-name {
  color: rgba(255, 149, 100, 0.9);
  font-family: "Inter", sans-serif;
  font-weight: 500;
  white-space: nowrap;
  -webkit-app-region: no-drag;
}

.logout-btn {
  font-family: "Inter", sans-serif;
  padding: 0.5rem 1rem;
  background: rgba(255, 100, 100, 0.2);
  border: 1px solid rgba(253, 50, 50, 0.5);
  border-radius: 0.5rem;
  color: rgba(255, 150, 150, 0.9);
  cursor: pointer;
  transition: all 0.2s ease;
  font-size: 0.9rem;
  font-weight: 500;
  white-space: nowrap;
  -webkit-app-region: no-drag;
}

.logout-btn:hover {
  background: rgba(255, 100, 100, 0.3);
  border-color: rgba(255, 100, 100, 0.8);
  color: rgba(255, 100, 100, 1);
}

.logout-btn:active {
  transform: scale(0.95);
}

.navbar {
  
  /*backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);*/
  padding: 0.8rem 1.5rem;
  -webkit-app-region: drag;
  position: relative;
  z-index: 1000;
  overflow: visible;
}

.navbar-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  max-width: 100%;
  margin: 0 auto;
  gap: 2rem;
}

.navbar-logo h2 {
  color: rgba(128, 137, 255, 0.836);
  font-size: 1.3rem;
  font-weight: bold;
  font-family: "Inter", sans-serif;
}

.nav-menu {
  display: flex;
  list-style: none;
  gap: 0.5rem;
  flex: 1;
  justify-content: center;
  -webkit-app-region: no-drag;
}

.nav-menu li:last-child {
  margin-left: auto;
}

.nav-btn {
  font-family: "Inter", sans-serif;
  padding: 0.6rem 2.2rem;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 0.2rem;
  color: rgb(255, 208, 186);
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 0.95rem;
  font-weight: 500;
}

.nav-btn:hover {
  background: rgba(112, 41, 204, 0.2);
  border-color: rgba(159, 100, 255, 0.6);
  color: rgb(221, 195, 255);
}

.nav-btn.active {
  background: linear-gradient(
    135deg,
    rgba(150, 66, 228, 0.808),
    rgba(8, 30, 128, 0.829)
  );
  border-color: rgba(168, 85, 247, 0.8);
  color: rgba(255, 255, 255, 0.9);
}

.profile-group {
  position: relative;
  display: flex;
  align-items: center;
  overflow: visible;
}

.profile-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-family: "Inter", sans-serif;
  padding: 0.6rem 1rem;
    background: linear-gradient(
    135deg,
    rgba(17, 13, 73, 0.4),
    rgba(0, 0, 0, 0.4)
  );
  border: 1px solid rgba(171, 87, 226, 0.3);
  border-radius: 0.2rem;
  color: rgba(255, 255, 255, 0.8);
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 0.95rem;
  font-weight: 500;
  white-space: nowrap;
}

.profile-avatar,
.profile-avatar-fallback {
  width: 1.8rem;
  height: 1.8rem;
  border-radius: 50%;
  flex: 0 0 1.8rem;
}

.profile-avatar {
  object-fit: cover;
}

.profile-avatar-fallback {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: rgba(99, 102, 241, 0.35);
  color: #fff;
}

.profile-btn:hover {
  background: rgba(99, 102, 241, 0.2);
  border-color: rgba(99, 102, 241, 0.6);
  color: rgba(99, 102, 241, 1);
  transform: scale(1.02);
}


.submenu {
  position: absolute;
  top: 100%;
  right: 0;
  margin-top: 0.5rem;
  background: rgba(20, 20, 40, 0.98);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid rgba(100, 200, 255, 0.3);
  border-radius: 0.6rem;
  min-width: 180px;
  z-index: 999999;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.5);
  animation: slideDown 0.2s ease;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.submenu-btn {
  display: block;
  width: 100%;
  padding: 0.7rem 1rem;
  background: transparent;
  border: none;
  color: rgba(255, 255, 255, 0.8);
  text-align: left;
  cursor: pointer;
  transition: all 0.2s ease;
  font-family: "Inter", sans-serif;
  font-size: 0.95rem;
  font-weight: 500;
}

.submenu-btn:hover {
  background: rgba(100, 200, 255, 0.15);
  color: rgba(100, 200, 255, 1);
  padding-left: 1.2rem;
}

.submenu-btn:active {
  background: rgba(100, 200, 255, 0.25);
}

.submenu-btn.logout-option {
  border-top: 1px solid rgba(100, 200, 255, 0.2);
  color: rgba(255, 150, 150, 0.9);
}

.submenu-btn.logout-option:hover {
  background: rgba(168, 85, 247, 0.15);
  color: rgba(255, 150, 150, 1);
}

.submenu-btn.active {
  background: rgba(100, 200, 255, 0.25);
  color: rgba(150, 220, 255, 1);
}

.submenu-btn.admin-menu-item {
  color: rgba(220, 180, 255, 0.95);
}

.submenu-btn.admin-menu-item:hover {
  background: rgba(180, 120, 255, 0.2);
}

.access-denied {
  color: rgba(255, 150, 150, 0.9);
  padding: 2rem;
  -webkit-app-region: no-drag;
}

.profile-link-chat {
  background: none;
  border: none;
  padding: 0 12px 4px 12px;
  color: rgba(150, 220, 255, 0.95);
  background-color: black;
  cursor: pointer;
  text-decoration: underline;
  font-size: 0.8rem;
  font-weight: 600;
  font-family: "Inter", sans-serif;
  text-align: left;
}

/*=====CONTENIDO PRINCIPAL=============================== */
.main-content {
  width: 100%;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  -webkit-app-region: no-drag;
}

.view-container {
  width: 100%;
  height: calc(100vh - 6.5rem);
  display: flex;
  align-items: center;
  justify-content: center;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* ===== RESPONSIVE ===== */
@media (max-width: 1024px) {
  .navbar-content {
    gap: 1rem;
  }

  .navbar-logo h2 {
    font-size: 0.8rem;
    margin-left: -0.5rem;
  }

  .nav-menu {
    gap: 0.3rem;
  }

  .nav-btn {
    padding: 0.5rem 0.8rem;
    font-size: 0.85rem;
  }
}

@media (max-width: 768px) {
  .navbar {
    padding: 0.6rem 1rem;
  }

  .navbar-content {
    gap: 0.2rem;
  }

  .nav-menu {
    gap: 0.2rem;
  }

  .nav-btn {
    padding: 0.4rem 0.6rem;
    font-size: 0.75rem;
  }

  .user-name {
    display: none;
  }

  .logout-btn {
    padding: 0.4rem 0.8rem;
    font-size: 0.8rem;
  }
}

.chat-button {
  position: fixed;
  bottom: 20px;
  right: 20px;
  width: 4rem;
  height: 4rem;
  border-radius: 2rem;
  background: rgba(26, 6, 61, 0.774);
  border: 1px solid rgb(120, 85, 201);
  color: rgb(231, 231, 231);
  font-size: 1.5rem;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(146, 61, 226, 0.596);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  -webkit-app-region: no-drag;
}
.notification-redcircle {
  position:absolute;
  margin-left: 3rem;
  margin-bottom: 3rem;
  width: 15px;
  height: 15px;
  background: red;
  border-radius: 50%;
}
.chat-button:hover {
  background: rgb(154, 100, 255);
  color: rgb(47, 14, 77);
  box-shadow: 0 6px 25px rgba(159, 100, 255, 0.6);
  transform: scale(1.1);
}

.chat-button:active {
  transform: scale(0.95);
}

.chat-panel {
  position: fixed;
  bottom: 95px;
  right: 16px;
  width: min(520px, 92vw);
  height: min(380px, 55vh);
  background: rgba(18, 18, 36, 0.97);
  border: 1px solid rgba(99, 102, 241, 0.4);
  border-radius: 0.35rem;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.55);
  display: flex;
  flex-direction: row;
  z-index: 99;
  backdrop-filter: blur(14px);
  -webkit-app-region: no-drag;
  animation: slideUp 0.28s ease;
  overflow: hidden;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.chat-sidebar {
  width: 38%;
  min-width: 130px;
  max-width: 180px;
  display: flex;
  flex-direction: column;
  border-right: 1px solid rgba(99, 102, 241, 0.22);
  background: rgba(0, 0, 0, 0.28);
}

.sidebar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.55rem 0.65rem;
  font-size: 0.82rem;
  font-weight: 700;
  color: rgba(246, 249, 255, 0.95);

}

.sidebar-close {
  background: none;
  border: none;
  color: rgba(186, 250, 255, 0.7);
  cursor: pointer;
  font-size: 0.9rem;
  padding: 0.15rem 0.35rem;
}

.chat-list {
  list-style: none;
  margin: 0;
  padding: 0.35rem 0;
  overflow-y: auto;
  flex: 1;
}

.chat-list-item {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.5rem 0.55rem;
  background: transparent;
  border: none;
  border-left: 3px solid transparent;
  cursor: pointer;
  text-align: left;
  color: rgb(255, 230, 210);
  font-family: "Inter", sans-serif;
  transition: background 0.15s ease, border-color 0.15s ease;
}

.chat-list-item:hover {
  background: rgba(99, 102, 241, 0.1);
}

.chat-list-item.active {
  background: rgba(99, 102, 241, 0.18);
  border-left-color: rgba(100, 162, 255, 0.95);
}

.chat-avatar {
  flex-shrink: 0;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.85rem;
  font-weight: 700;
  background: linear-gradient(
    135deg,
    rgba(103, 12, 139, 0.55),
    rgba(168, 85, 247, 0.6)
  );
  color: #fff;
  overflow: hidden;
}

.chat-avatar-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.event-chat-avatar {
  background: linear-gradient(
    135deg,
    rgba(255, 162, 100, 0.9),
    rgba(255, 100, 50, 0.85)
  );
  color: rgba(255, 255, 255, 0.95);
}

.chat-notification-dot {
  flex-shrink: 0;
  width: 10px;
  height: 10px;
  background: #ff3b30;
  border-radius: 50%;
  box-shadow: 0 0 6px rgba(255, 59, 48, 0.6);
}

.group-avatar {
  background: linear-gradient(
    135deg,
    rgba(99, 102, 241, 0.9),
    rgba(168, 85, 247, 0.85)
  );
  color: rgba(255, 255, 255, 0.95);
}

.message-avatar {
  flex-shrink: 0;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  object-fit: cover;
  cursor: pointer;
  align-self: flex-start;
  margin-top: 5px;
}

.message-avatar-placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(
    135deg,
    rgba(103, 12, 139, 0.55),
    rgba(168, 85, 247, 0.6)
  );
  color: #fff;
  font-size: 0.75rem;
  font-weight: 700;
}

.message.user {
  flex-direction: row-reverse;

}

.message.bot {
  flex-direction: row;
  justify-content: flex-start;
}
/*
.message.user .message-avatar,
.message.user .message-avatar-placeholder {
  align-self: flex-bottom;
}*/

.chat-list-info {
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 0.1rem;
}

.chat-list-name {
  font-size: 0.78rem;
  font-weight: 600;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.chat-list-preview {
  font-size: 0.65rem;
  opacity: 0.55;
}

.sidebar-hint {
  margin: 0;
  padding: 0.5rem 0.6rem 0.75rem;
  font-size: 0.68rem;
  line-height: 1.35;
  color: rgba(255, 208, 186, 0.5);
}

.chat-conversation {
  flex: 1;
  min-width: 0;
  min-height: 0;
  display: flex;
  flex-direction: column;
}

.conversation-header {
  padding: 0.55rem 0.75rem;
  border-bottom: 1px solid rgba(191, 184, 255, 0.521);
  background: rgba(255, 162, 100, 0.06);
}

.conversation-header h3 {
  margin: 0;
  font-size: 0.88rem;
  font-family: "Inter", sans-serif;
  color: rgb(255, 255, 255);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.no-chat-selected {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  color: rgba(255, 208, 186, 0.45);
  font-size: 0.85rem;
}

.chat-messages {
  flex: 1;
  overflow-y: auto;
  overflow-x: hidden;
  padding: 10px 12px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  min-height: 0;
}

.message {
  display: flex;
  align-items: flex-end;
  gap: 6px;
  animation: messageIn 0.3s ease;
}

@keyframes messageIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.message-content {
  display: flex;
  flex-direction: column;
  max-width: 70%;
}

.message p {
  margin: 0;
  padding: 10px 12px;
  border-radius: 8px;
  word-wrap: break-word;
  font-family: "Inter", sans-serif;
  font-size: 0.95rem;
}

.message.user p {
  background: rgba(255, 162, 100, 0.55);
  color: rgba(20, 8, 5, 0.95);
}

.message.bot p {
  background: rgba(255, 255, 255, 0.1);
  color: rgba(255, 230, 210, 0.95);
}


.message-time {
  font-size: 0.75rem;
  color: rgba(255, 255, 255, 0.5);
  padding: 2px 12px 0 12px;
  font-family: "Inter", sans-serif;
}

.chat-input {
  display: flex;
  gap: 6px;
  padding: 8px 10px;
  border-top: 1px solid rgba(99, 102, 241, 0.25);
  background: rgba(12, 12, 28, 0.95);
}

.chat-input input {
  flex: 1;
  padding: 7px 10px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(135, 183, 255, 0.603);
  border-radius: 0.2rem;
  color: white;
  font-family: "Inter", sans-serif;
  font-size: 0.85rem;
  outline: none;
}

.chat-input input:focus {
  border-color: rgba(255, 149, 100, 0.7);
}

.chat-input button {
  padding: 7px 12px;
  background: rgba(196, 204, 255, 0.9);
  border: 1px solid rgba(168, 85, 247, 0.7);
  border-radius: 0.2rem;
  color: rgba(20, 8, 5, 0.95);
  cursor: pointer;
  font-family: "Inter", sans-serif;
  font-size: 0.82rem;
  font-weight: 600;
}

.chat-input button:hover {
  background: rgba(100, 200, 255, 0.8);
  box-shadow: 0 0 10px rgba(100, 200, 255, 0.3);
}

.chat-input button:active {
  transform: scale(0.95);
}

.chat-messages::-webkit-scrollbar {
  width: 8px;
}

.chat-messages::-webkit-scrollbar-track {
  background: rgba(99, 102, 241, 0.05);
  border-radius: 10px;
}

.chat-messages::-webkit-scrollbar-thumb {
  background: linear-gradient(
    180deg,
    rgba(99, 102, 241, 0.6),
    rgba(168, 85, 247, 0.6)
  );
  border-radius: 10px;
  border: 2px solid rgba(99, 102, 241, 0.1);
}

.chat-messages::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(
    180deg,
    rgba(99, 102, 241, 0.8),
    rgba(168, 85, 247, 0.8)
  );
}
.chat-panel,
.chat-sidebar,
.chat-conversation {
  min-height: 0;
}
.chat-icon{background-image: url("http://localhost:5000/event-images/chaticon.png");
  position: relative;
  background-size: 100%;
  width:2.5rem;
  height: 2.5rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  overflow: hidden;
  background-size: cover;
  background-position: center;
}
.shared-event-card {
  display: flex;
  flex-direction: column;
  background: rgba(29, 14, 43, 0.5);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 0.4rem;
  overflow: hidden;
  cursor: pointer;
  transition: all 0.2s ease;
  
  max-width: 100%;
}

.shared-event-card:hover {
  border-color: rgba(99, 102, 241, 0.6);
  transform: translateY(-1px);
  background: rgba(29, 14, 43, 0.7);
}

.shared-event-image-container {
  width: 100%;
  height: 100px;
  overflow: hidden;
}

.shared-event-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.shared-event-details {
  padding: 6px 8px;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.shared-event-details h5 {
  margin: 0;
  font-size: 0.8rem;
  color: rgb(255, 255, 255);
  font-weight: 600;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.shared-event-date {
  margin: 0;
  font-size: 0.72rem;
  color: rgb(96, 168, 250);
}

.shared-event-distance {
  margin: 0;
  font-size: 0.7rem;
  color: rgba(184, 245, 184, 0.85);
  font-weight: 500;
}

.shared-event-location {
  margin: 0;
  font-size: 0.7rem;
  color: rgba(255, 255, 255, 0.6);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.shared-route-card {
  max-width: 100%;
  overflow: hidden;
  border: 1px solid rgba(139, 92, 246, 0.45);
  border-radius: 0.4rem;
  background: rgba(29, 14, 43, 0.6);
}

.shared-route-details {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  padding: 0.65rem 0.75rem;
}

.shared-route-details h5,
.shared-route-details p {
  margin: 0;
}

.shared-route-details h5 {
  color: white;
  font-size: 0.85rem;
}

.shared-route-details p {
  color: rgba(255, 255, 255, 0.65);
  font-size: 0.72rem;
}

.shared-route-open {
  align-self: flex-start;
  padding: 0.4rem 0.7rem;
  border: 1px solid rgba(139, 92, 246, 0.6);
  border-radius: 0.3rem;
  color: white;
  background: rgba(139, 92, 246, 0.4);
  font: inherit;
  font-size: 0.75rem;
  cursor: pointer;
}

.shared-route-open:hover {
  background: rgba(139, 92, 246, 0.7);
}

</style>
