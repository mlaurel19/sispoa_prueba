<template>
    <div class="login-page bg-light">
        <div class="login-box">
            <transition name="fade" appear>
                <div class="card card-outline card-primary shadow-lg">
                    <div class="card-header text-center border-bottom-0 pb-0">
                        <img :src="logo" alt="Logo" class="img-fluid mb-2" style="max-height: 80px" />
                        <h1 class="h3 text-primary font-weight-bold mb-0" v-text="empresa"></h1>
                        <p class="text-muted small mt-2">Sistema de Planificación Operativa Anual</p>
                    </div>
                    <div class="card-body pt-3">
                        <transition name="slide-fade">
                            <div class="alert alert-danger alert-dismissible fade show" role="alert" v-if="error">
                                <i class="fas fa-exclamation-triangle mr-2"></i>
                                <strong>Error:</strong> Usuario o contraseña incorrectos
                                <button type="button" class="close" @click="error = false" aria-label="Close">
                                    <span aria-hidden="true">&times;</span>
                                </button>
                            </div>
                        </transition>

                        <transition name="slide-fade">
                            <div class="alert alert-danger alert-dismissible fade show" role="alert" v-if="Object.keys(errors).length > 0">
                                <i class="fas fa-exclamation-circle mr-2"></i>
                                <strong>Campos requeridos:</strong>
                                <ul class="mb-0 mt-1">
                                    <li v-if="errors.usuario">{{ errors.usuario[0] }}</li>
                                    <li v-if="errors.password">{{ errors.password[0] }}</li>
                                </ul>
                                <button type="button" class="close" @click="errors = []" aria-label="Close">
                                    <span aria-hidden="true">&times;</span>
                                </button>
                            </div>
                        </transition>

                        <form @submit.prevent="login()" novalidate>
                            <div class="form-group">
                                <label for="usuario" class="font-weight-bold">
                                    <i class="fas fa-user text-primary mr-1"></i>Usuario
                                </label>
                                <div class="input-group input-group-lg">
                                    <input
                                        type="text"
                                        id="usuario"
                                        class="form-control"
                                        :class="{'is-invalid': errors.usuario}"
                                        placeholder="Ingresa tu usuario"
                                        v-model="usuario"
                                        @keypress.enter="login()"
                                        autofocus
                                        autocomplete="username"
                                    />
                                    <div class="input-group-append">
                                        <span class="input-group-text bg-primary text-white">
                                            <i class="fas fa-user"></i>
                                        </span>
                                    </div>
                                    <div class="invalid-feedback" v-if="errors.usuario">
                                        {{ errors.usuario[0] }}
                                    </div>
                                </div>
                            </div>

                            <div class="form-group">
                                <label for="password" class="font-weight-bold">
                                    <i class="fas fa-lock text-primary mr-1"></i>Contraseña
                                </label>
                                <div class="input-group input-group-lg contenedor_contrasenia">
                                    <input
                                        :type="muestra ? 'text' : 'password'"
                                        id="password"
                                        class="form-control"
                                        :class="{'is-invalid': errors.password}"
                                        placeholder="Ingresa tu contraseña"
                                        v-model="password"
                                        @keypress.enter="login()"
                                        autocomplete="current-password"
                                    />
                                    <div class="input-group-append">
                                        <span
                                            class="input-group-text ojo_contrasenia"
                                            @click="toggleContrasenia"
                                            style="cursor: pointer"
                                            :title="muestra ? 'Ocultar contraseña' : 'Mostrar contraseña'"
                                        >
                                            <i
                                                class="fas"
                                                :class="{
                                                    'fa-eye-slash': !muestra,
                                                    'fa-eye': muestra,
                                                }"
                                            ></i>
                                        </span>
                                        <span class="input-group-text bg-primary text-white">
                                            <i class="fas fa-lock"></i>
                                        </span>
                                    </div>
                                    <div class="invalid-feedback" v-if="errors.password">
                                        {{ errors.password[0] }}
                                    </div>
                                </div>
                            </div>

                            <div class="row mt-4">
                                <div class="col-12">
                                    <button
                                        type="submit"
                                        class="btn btn-primary btn-lg btn-block font-weight-bold"
                                        :disabled="fullscreenLoading"
                                    >
                                        <span v-if="fullscreenLoading">
                                            <i class="fas fa-spinner fa-spin mr-2"></i>
                                            Iniciando sesión...
                                        </span>
                                        <span v-else>
                                            <i class="fas fa-sign-in-alt mr-2"></i>
                                            Iniciar Sesión
                                        </span>
                                    </button>
                                </div>
                            </div>
                        </form>
                    </div>
                </div>
            </transition>
        </div>
    </div>
</template>

<script>
export default {
    props: {
        key_secret: {
            type: String,
            default: "key reCaptcha Google",
        },
        empresa: { 
            type: String, 
            default: "SISPOA" 
        },
        logo: {
            type: String,
            default: "/imgs/logo.png",
        },
        configuracion: {
            type: String,
            default: "",
        },
    },
    data() {
        return {
            usuario: "",
            password: "",
            error: false,
            fullscreenLoading: false,
            muestra: false,
            errors: {},
        };
    },
    methods: {
        login() {
            this.error = false;
            this.errors = {};
            this.fullscreenLoading = true;
            
            axios
                .post("/login", {
                    usuario: this.usuario,
                    password: this.password,
                })
                .then((res) => {
                    let user = res.data.user;
                    setTimeout(() => {
                        this.obtienePermisos(user);
                    }, 50);
                })
                .catch((error) => {
                    this.fullscreenLoading = false;
                    if (error.response) {
                        if (error.response.status === 422) {
                            this.errors = error.response.data.errors || {};
                        } else {
                            this.error = true;
                            this.password = "";
                        }
                    } else {
                        this.error = true;
                    }
                });
        },
        obtienePermisos(user) {
            axios.get("/admin/usuarios/getPermisos/" + user.id)
                .then((res) => {
                    this.error = false;
                    this.$router.push({ name: "inicio" });
                    localStorage.setItem("configuracion", this.configuracion);
                    localStorage.setItem("permisos", JSON.stringify(res.data));
                    localStorage.setItem("user", JSON.stringify(user));
                    localStorage.setItem("reproducir_audio", "si");
                    location.reload();
                })
                .catch(() => {
                    this.fullscreenLoading = false;
                });
        },
        toggleContrasenia() {
            this.muestra = !this.muestra;
        },
    },
};
</script>

<style>
.login-page {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, #ffffff 0%, #ffffff 30%, #1a237e 70%, #0d47a1 100%);
}

.login-box {
    width: 420px;
    max-width: 90%;
}

.card {
    border-radius: 10px;
    border: none;
    overflow: hidden;
}

.card-header {
    background: white;
    border-bottom: 2px solid #007bff;
    padding: 1.5rem 1.5rem 1rem;
}

.form-group {
    margin-bottom: 1.25rem;
}

.form-group label {
    margin-bottom: 0.5rem;
    color: #495057;
}

.input-group-text {
    border: 1px solid #ced4da;
    transition: all 0.3s ease;
}

.input-group-text.bg-primary {
    background-color: #007bff !important;
    border-color: #007bff;
}

.form-control {
    border-right: none;
    transition: all 0.3s ease;
}

.form-control:focus {
    box-shadow: 0 0 0 0.2rem rgba(0, 123, 255, 0.25);
    border-color: #007bff;
}

.ojo_contrasenia {
    cursor: pointer;
    min-width: 45px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.btn-primary {
    transition: all 0.3s ease;
    border-radius: 5px;
    padding: 0.75rem;
}

.btn-primary:hover:not(:disabled) {
    transform: translateY(-1px);
    box-shadow: 0 4px 8px rgba(0, 123, 255, 0.3);
}

.btn-primary:disabled {
    opacity: 0.7;
    cursor: not-allowed;
}

.alert {
    border-radius: 5px;
    font-size: 0.9rem;
}

.fade-enter-active, .fade-leave-active {
    transition: opacity 0.5s;
}
.fade-enter, .fade-leave-to {
    opacity: 0;
}

.slide-fade-enter-active {
    transition: all 0.3s ease;
}
.slide-fade-leave-active {
    transition: all 0.3s cubic-bezier(1, 0.5, 0.8, 1);
}
.slide-fade-enter, .slide-fade-leave-to {
    transform: translateY(-10px);
    opacity: 0;
}
</style>
