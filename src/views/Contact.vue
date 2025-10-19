<script setup lang="ts">
import { ref, reactive } from "vue";

// Contact form data
const formData = reactive({
  name: "",
  email: "",
  subject: "",
  message: "",
});

// Form state
const isSubmitting = ref(false);
const isSubmitted = ref(false);
const formErrors = ref<Record<string, string>>({});

// Contact information
const contactInfo = ref([
  {
    icon: "📧",
    label: "Email",
    value: "contact@company.com",
    link: "mailto:contact@company.com"
  },
  {
    icon: "📞",
    label: "Teléfono",
    value: "+34 123 456 789",
    link: "tel:+34123456789"
  },
  {
    icon: "📍",
    label: "Dirección",
    value: "Calle Principal 123, 28001 Madrid, España",
    link: "https://maps.google.com/?q=Madrid,España"
  },
  {
    icon: "🕒",
    label: "Horario",
    value: "Lun - Vie: 9:00 - 18:00",
    link: null
  }
]);

// Social media links
const socialLinks = ref([
  {
    name: "LinkedIn",
    icon: "💼",
    url: "https://linkedin.com/company/example"
  },
  {
    name: "Twitter",
    icon: "🐦",
    url: "https://twitter.com/example"
  },
  {
    name: "Instagram",
    icon: "📸",
    url: "https://instagram.com/example"
  },
  {
    name: "Facebook",
    icon: "👥",
    url: "https://facebook.com/example"
  }
]);

// Form validation
const validateForm = () => {
  const errors: Record<string, string> = {};

  if (!formData.name.trim()) {
    errors.name = "El nombre es requerido";
  }

  if (!formData.email.trim()) {
    errors.email = "El email es requerido";
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
    errors.email = "El formato del email no es válido";
  }

  if (!formData.subject.trim()) {
    errors.subject = "El asunto es requerido";
  }

  if (!formData.message.trim()) {
    errors.message = "El mensaje es requerido";
  } else if (formData.message.trim().length < 10) {
    errors.message = "El mensaje debe tener al menos 10 caracteres";
  }

  formErrors.value = errors;
  return Object.keys(errors).length === 0;
};

// Submit form
const submitForm = async () => {
  if (!validateForm()) {
    return;
  }

  isSubmitting.value = true;

  try {
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 2000));
    
    // Reset form
    Object.assign(formData, {
      name: "",
      email: "",
      subject: "",
      message: "",
    });
    
    isSubmitted.value = true;
    
    // Hide success message after 5 seconds
    setTimeout(() => {
      isSubmitted.value = false;
    }, 5000);
    
  } catch (error) {
    console.error("Error sending message:", error);
  } finally {
    isSubmitting.value = false;
  }
};

// Clear form errors when user types
const clearError = (field: string) => {
  if (formErrors.value[field]) {
    delete formErrors.value[field];
  }
};
</script>

<template>
  <div class="contact">
    <div class="contact-header">
      <h1>📞 Contacto</h1>
      <p class="subtitle">¿Tienes alguna pregunta? ¡Nos encantaría escucharte!</p>
    </div>

    <div class="contact-content">
      <!-- Contact Information -->
      <div class="contact-info">
        <h2>📋 Información de Contacto</h2>
        
        <div class="info-grid">
          <div 
            v-for="info in contactInfo" 
            :key="info.label"
            class="info-item"
            :class="{ 'clickable': info.link }"
            @click="info.link && window.open(info.link, '_blank')"
          >
            <span class="info-icon">{{ info.icon }}</span>
            <div class="info-content">
              <h3>{{ info.label }}</h3>
              <p>{{ info.value }}</p>
            </div>
          </div>
        </div>

        <!-- Social Media -->
        <div class="social-section">
          <h3>🌐 Síguenos en Redes Sociales</h3>
          <div class="social-links">
            <a 
              v-for="social in socialLinks"
              :key="social.name"
              :href="social.url"
              target="_blank"
              rel="noopener noreferrer"
              class="social-link"
              :title="social.name"
            >
              <span class="social-icon">{{ social.icon }}</span>
              <span class="social-name">{{ social.name }}</span>
            </a>
          </div>
        </div>
      </div>

      <!-- Contact Form -->
      <div class="contact-form">
        <h2>✉️ Envíanos un Mensaje</h2>
        
        <!-- Success Message -->
        <div v-if="isSubmitted" class="success-message">
          <h3>🎉 ¡Mensaje Enviado!</h3>
          <p>Gracias por contactarnos. Te responderemos pronto.</p>
        </div>

        <form v-else @submit.prevent="submitForm" class="form">
          <div class="form-row">
            <div class="form-group">
              <label for="name">Nombre *</label>
              <input
                id="name"
                v-model="formData.name"
                type="text"
                placeholder="Tu nombre completo"
                :class="{ 'error': formErrors.name }"
                @input="clearError('name')"
              />
              <span v-if="formErrors.name" class="error-message">{{ formErrors.name }}</span>
            </div>

            <div class="form-group">
              <label for="email">Email *</label>
              <input
                id="email"
                v-model="formData.email"
                type="email"
                placeholder="tu@email.com"
                :class="{ 'error': formErrors.email }"
                @input="clearError('email')"
              />
              <span v-if="formErrors.email" class="error-message">{{ formErrors.email }}</span>
            </div>
          </div>

          <div class="form-group">
            <label for="subject">Asunto *</label>
            <input
              id="subject"
              v-model="formData.subject"
              type="text"
              placeholder="¿De qué quieres hablarnos?"
              :class="{ 'error': formErrors.subject }"
              @input="clearError('subject')"
            />
            <span v-if="formErrors.subject" class="error-message">{{ formErrors.subject }}</span>
          </div>

          <div class="form-group">
            <label for="message">Mensaje *</label>
            <textarea
              id="message"
              v-model="formData.message"
              rows="6"
              placeholder="Escribe tu mensaje aquí... (mínimo 10 caracteres)"
              :class="{ 'error': formErrors.message }"
              @input="clearError('message')"
            ></textarea>
            <span v-if="formErrors.message" class="error-message">{{ formErrors.message }}</span>
          </div>

          <button 
            type="submit" 
            class="submit-btn"
            :disabled="isSubmitting"
          >
            <span v-if="isSubmitting">🔄 Enviando...</span>
            <span v-else>🚀 Enviar Mensaje</span>
          </button>
        </form>
      </div>
    </div>

    <!-- FAQ Section -->
    <div class="faq-section">
      <h2>❓ Preguntas Frecuentes</h2>
      <div class="faq-grid">
        <div class="faq-item">
          <h3>¿Cuánto tiempo tardan en responder?</h3>
          <p>Normalmente respondemos en menos de 24 horas durante días laborables.</p>
        </div>
        <div class="faq-item">
          <h3>¿Ofrecen soporte técnico?</h3>
          <p>Sí, ofrecemos soporte técnico completo para todos nuestros productos y servicios.</p>
        </div>
        <div class="faq-item">
          <h3>¿Puedo programar una reunión?</h3>
          <p>¡Por supuesto! Menciona en tu mensaje que te gustaría programar una reunión.</p>
        </div>
        <div class="faq-item">
          <h3>¿Trabajan con empresas internacionales?</h3>
          <p>Sí, trabajamos con clientes de todo el mundo. Contáctanos para más detalles.</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.contact {
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

.contact-header {
  text-align: center;
  margin-bottom: 3rem;
}

.contact-header h1 {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #42b883;
  background: linear-gradient(135deg, #42b883, #35495e);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.subtitle {
  font-size: 1.3rem;
  color: #666;
  margin-bottom: 0;
}

.contact-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  margin-bottom: 4rem;
}

/* Contact Info */
.contact-info h2 {
  color: #35495e;
  margin-bottom: 2rem;
  font-size: 1.8rem;
}

.info-grid {
  display: grid;
  gap: 1.5rem;
  margin-bottom: 3rem;
}

.info-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1.5rem;
  background: #f8f9fa;
  border-radius: 12px;
  transition: all 0.3s ease;
  border-left: 4px solid #42b883;
}

.info-item.clickable {
  cursor: pointer;
}

.info-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(66, 184, 131, 0.15);
  background: #f0f8f5;
}

.info-icon {
  font-size: 2rem;
  min-width: 3rem;
  text-align: center;
}

.info-content h3 {
  margin: 0 0 0.5rem 0;
  color: #35495e;
  font-size: 1.1rem;
  font-weight: 600;
}

.info-content p {
  margin: 0;
  color: #666;
  font-size: 1rem;
}

/* Social Media */
.social-section h3 {
  color: #35495e;
  margin-bottom: 1rem;
  font-size: 1.3rem;
}

.social-links {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
}

.social-link {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem;
  background: #fff;
  border: 2px solid #e9ecef;
  border-radius: 8px;
  text-decoration: none;
  color: #35495e;
  transition: all 0.3s ease;
  font-weight: 500;
}

.social-link:hover {
  border-color: #42b883;
  background: #42b883;
  color: white;
  transform: translateY(-2px);
}

.social-icon {
  font-size: 1.5rem;
}

.social-name {
  font-size: 0.9rem;
}

/* Contact Form */
.contact-form h2 {
  color: #35495e;
  margin-bottom: 2rem;
  font-size: 1.8rem;
}

.success-message {
  background: linear-gradient(135deg, #42b883, #35495e);
  color: white;
  padding: 2rem;
  border-radius: 12px;
  text-align: center;
  animation: slideIn 0.5s ease-out;
}

.success-message h3 {
  margin: 0 0 1rem 0;
  font-size: 1.5rem;
}

.success-message p {
  margin: 0;
  font-size: 1.1rem;
  opacity: 0.9;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group label {
  font-weight: 600;
  color: #35495e;
  font-size: 1rem;
}

.form-group input,
.form-group textarea {
  padding: 1rem;
  border: 2px solid #e9ecef;
  border-radius: 8px;
  font-size: 1rem;
  transition: all 0.3s ease;
  font-family: inherit;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #42b883;
  box-shadow: 0 0 0 3px rgba(66, 184, 131, 0.1);
}

.form-group input.error,
.form-group textarea.error {
  border-color: #e74c3c;
  box-shadow: 0 0 0 3px rgba(231, 76, 60, 0.1);
}

.error-message {
  color: #e74c3c;
  font-size: 0.875rem;
  font-weight: 500;
}

.submit-btn {
  padding: 1.25rem 2rem;
  background: linear-gradient(135deg, #42b883, #35495e);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  align-self: flex-start;
}

.submit-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(66, 184, 131, 0.3);
}

.submit-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

/* FAQ Section */
.faq-section {
  margin-top: 4rem;
  padding-top: 3rem;
  border-top: 2px solid #e9ecef;
}

.faq-section h2 {
  color: #35495e;
  margin-bottom: 2rem;
  font-size: 2rem;
  text-align: center;
}

.faq-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
}

.faq-item {
  background: #f8f9fa;
  padding: 2rem;
  border-radius: 12px;
  transition: all 0.3s ease;
  border-left: 4px solid #42b883;
}

.faq-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(66, 184, 131, 0.15);
}

.faq-item h3 {
  color: #35495e;
  margin: 0 0 1rem 0;
  font-size: 1.2rem;
}

.faq-item p {
  color: #666;
  margin: 0;
  line-height: 1.6;
}

/* Animations */
@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Responsive Design */
@media (max-width: 768px) {
  .contact {
    padding: 1rem;
  }
  
  .contact-header h1 {
    font-size: 2.5rem;
  }
  
  .subtitle {
    font-size: 1.1rem;
  }
  
  .contact-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  
  .form-row {
    grid-template-columns: 1fr;
  }
  
  .social-links {
    grid-template-columns: 1fr;
  }
  
  .faq-grid {
    grid-template-columns: 1fr;
  }
  
  .info-item {
    padding: 1rem;
  }
  
  .faq-item {
    padding: 1.5rem;
  }
}

@media (max-width: 480px) {
  .contact-header h1 {
    font-size: 2rem;
  }
  
  .subtitle {
    font-size: 1rem;
  }
  
  .info-item {
    flex-direction: column;
    text-align: center;
    gap: 0.5rem;
  }
  
  .info-content h3 {
    font-size: 1rem;
  }
  
  .info-content p {
    font-size: 0.9rem;
  }
}

/* Dark mode support */
@media (prefers-color-scheme: dark) {
  .info-item {
    background: #2a2a2a;
    color: #e9ecef;
  }
  
  .info-item:hover {
    background: #333;
  }
  
  .social-link {
    background: #2a2a2a;
    border-color: #444;
    color: #e9ecef;
  }
  
  .faq-item {
    background: #2a2a2a;
  }
  
  .form-group input,
  .form-group textarea {
    background: #2a2a2a;
    border-color: #444;
    color: #e9ecef;
  }
}
</style>