<template>
    <div class="content-wrapper">
        <transition name="fade" appear>
            <section class="content-header">
                <div class="container-fluid">
                    <!-- Bienvenida -->
                    <div class="row mb-4" v-if="configuracion && user">
                        <div class="col-12">
                            <div class="card bg-primary text-white shadow-lg border-0">
                                <div class="card-body p-4">
                                    <div class="d-flex align-items-center justify-content-between">
                                        <div>
                                            <h2 class="mb-2 font-weight-bold">
                                                <i class="fas fa-building mr-2"></i>
                                                {{ configuracion.nombre_sistema }}
                                            </h2>
                                            <h4 class="mb-0 text-white-50">
                                                <i class="fas fa-user-circle mr-2"></i>
                                                ¡Bienvenido, {{ user.full_name }}!
                                            </h4>
                                        </div>
                                        <div class="d-none d-md-block">
                                            <i class="fas fa-chart-line" style="font-size: 4rem; opacity: 0.3"></i>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Info Boxes - Estadísticas -->
                    <div class="row mb-4" v-if="listInfoBox.length > 0">
                        <div
                            class="col-12 col-sm-6 col-md-3"
                            v-for="(item, index) in listInfoBox"
                            :key="index"
                        >
                            <div class="info-box shadow-sm h-100">
                                <span
                                    class="info-box-icon elevation-1"
                                    :class="item.color"
                                >
                                    <i :class="item.icon"></i>
                                </span>
                                <div class="info-box-content">
                                    <span class="info-box-text text-muted">{{ item.label }}</span>
                                    <span class="info-box-number font-weight-bold">{{ item.cantidad }}</span>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Misión, Visión y Objetivos -->
                    <div class="row">
                        <div class="col-lg-4 mb-3">
                            <div class="card shadow-sm h-100 border-0">
                                <div class="card-header bg-primary text-white border-0">
                                    <h5 class="mb-0">
                                        <i class="fas fa-bullseye mr-2"></i>Misión
                                    </h5>
                                </div>
                                <div class="card-body">
                                    <div class="text-justify" v-html="htmlMision"></div>
                                </div>
                            </div>
                        </div>

                        <div class="col-lg-4 mb-3">
                            <div class="card shadow-sm h-100 border-0">
                                <div class="card-header bg-success text-white border-0">
                                    <h5 class="mb-0">
                                        <i class="fas fa-eye mr-2"></i>Visión
                                    </h5>
                                </div>
                                <div class="card-body">
                                    <div class="text-justify" v-html="htmlVision"></div>
                                </div>
                            </div>
                        </div>

                        <div class="col-lg-4 mb-3">
                            <div class="card shadow-sm h-100 border-0">
                                <div class="card-header bg-info text-white border-0">
                                    <h5 class="mb-0">
                                        <i class="fas fa-flag mr-2"></i>Objetivos Estratégicos
                                    </h5>
                                </div>
                                <div class="card-body">
                                    <div class="text-justify" v-html="htmlObjetivos"></div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Botones de acceso rápido -->
                    <div class="row mt-4">
                        <div class="col-12">
                            <div class="card shadow-sm border-0">
                                <div class="card-header bg-light border-bottom">
                                    <h5 class="mb-0">
                                        <i class="fas fa-bolt mr-2 text-warning"></i>
                                        Acceso Rápido
                                    </h5>
                                </div>
                                <div class="card-body">
                                    <div class="row">
                                        <div class="col-6 col-md-3 mb-2" v-if="permisos.includes('formulario_uno.index')">
                                            <router-link :to="{ name: 'formulario_uno.index' }" class="btn btn-outline-primary btn-block">
                                                <i class="fas fa-file-alt d-block mb-1" style="font-size: 1.5rem"></i>
                                                Formulario 1
                                            </router-link>
                                        </div>
                                        <div class="col-6 col-md-3 mb-2" v-if="permisos.includes('formulario_cuatro.index')">
                                            <router-link :to="{ name: 'formulario_cuatro.index' }" class="btn btn-outline-success btn-block">
                                                <i class="fas fa-file-contract d-block mb-1" style="font-size: 1.5rem"></i>
                                                Formulario 4
                                            </router-link>
                                        </div>
                                        <div class="col-6 col-md-3 mb-2" v-if="permisos.includes('certificacions.index')">
                                            <router-link :to="{ name: 'certificacions.index' }" class="btn btn-outline-info btn-block">
                                                <i class="fas fa-certificate d-block mb-1" style="font-size: 1.5rem"></i>
                                                Certificaciones
                                            </router-link>
                                        </div>
                                        <div class="col-6 col-md-3 mb-2" v-if="permisos.includes('reportes.ejecucion_presupuestos')">
                                            <router-link :to="{ name: 'reportes.ejecucion_presupuestos' }" class="btn btn-outline-warning btn-block">
                                                <i class="fas fa-chart-bar d-block mb-1" style="font-size: 1.5rem"></i>
                                                Reportes
                                            </router-link>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>
        </transition>
    </div>
</template>

<script>
export default {
    data() {
        return {
            fullscreenLoading: true,
            loadingWindow: null,
            configuracion: null,
            user: null,
            permisos: [],
            listInfoBox: [],
            htmlMision: "",
            htmlVision: "",
            htmlObjetivos: "",
        };
    },
    mounted() {
        this.loadingWindow = Loading.service({
            fullscreen: true,
            text: 'Cargando...'
        });
        
        this.configuracion = JSON.parse(localStorage.getItem("configuracion") || '{}');
        this.user = JSON.parse(localStorage.getItem("user") || '{}');
        this.permisos = JSON.parse(localStorage.getItem("permisos") || '[]');
        
        Promise.all([
            this.getInfoBox(),
            this.getMision(),
            this.getVision(),
            this.getObjetivos()
        ]).then(() => {
            if (this.loadingWindow) {
                this.loadingWindow.close();
            }
        }).catch(() => {
            if (this.loadingWindow) {
                this.loadingWindow.close();
            }
        });
    },
    methods: {
        getInfoBox() {
            return axios.get("/admin/usuarios/getInfoBox")
                .then((res) => {
                    this.listInfoBox = res.data;
                })
                .catch(() => {});
        },
        getMision() {
            return axios.get("/pei/mision")
                .then((response) => {
                    this.htmlMision = response.data;
                })
                .catch(() => {});
        },
        getVision() {
            return axios.get("/pei/vision")
                .then((response) => {
                    this.htmlVision = response.data;
                })
                .catch(() => {});
        },
        getObjetivos() {
            return axios.get("/pei/objetivos")
                .then((response) => {
                    this.htmlObjetivos = response.data;
                })
                .catch(() => {});
        },
    },
};
</script>

<style scoped>
.content-wrapper {
    background-color: #f4f6f9;
}

.card {
    transition: all 0.3s ease;
}

.card:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1) !important;
}

.info-box {
    border-radius: 8px;
    transition: all 0.3s ease;
}

.info-box:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1) !important;
}

.btn-outline-primary,
.btn-outline-success,
.btn-outline-info,
.btn-outline-warning {
    border-width: 2px;
    transition: all 0.3s ease;
    padding: 1rem 0.5rem;
}

.btn-outline-primary:hover,
.btn-outline-success:hover,
.btn-outline-info:hover,
.btn-outline-warning:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.text-justify {
    line-height: 1.6;
}

.fade-enter-active,
.fade-leave-active {
    transition: opacity 0.5s ease;
}
.fade-enter,
.fade-leave-to {
    opacity: 0;
}
</style>
