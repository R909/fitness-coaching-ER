title Fitness-Coaching-ER

USERS {
  user_id int PK
  full_name varchar
  email varchar UNIQUE
  password varchar
  phone varchar
  role enum('trainer','client','admin')
  profile_photo_url varchar
  bio text
  created_at datetime
  updated_at datetime
}

TRAINERS {
  trainer_id int PK
  user_id int FK UNIQUE
  specialization varchar
  years_of_experience int
  instagram_handle varchar
  is_active boolean
}

CLIENTS {
  client_id int PK
  user_id int FK UNIQUE
  date_of_birth date
  gender enum('male','female','other')
  height_cm decimal
  fitness_goal varchar
  health_conditions text
  joined_at datetime
}

PROGRAMS {
  program_id int PK
  trainer_id int FK
  title varchar
  description text
  duration_weeks int
  price decimal
  program_type enum('one_time','subscription')
  billing_cycle enum('one_time','monthly','quarterly')
  includes_diet_plan boolean
  includes_workout_plan boolean
  includes_consultations boolean
  is_active boolean
  created_at datetime
}

ENROLLMENTS {
  enrollment_id int PK
  client_id int FK
  program_id int FK
  start_date date
  end_date date
  status enum('active','paused','completed','cancelled')
  auto_renew boolean
  enrolled_at datetime
}

SESSIONS {
  session_id int PK
  enrollment_id int FK
  trainer_id int FK
  client_id int FK
  session_type enum('consultation','live_coaching','group_session','onboarding')
  scheduled_at datetime
  duration_minutes int
  platform varchar
  meeting_link varchar
  status enum('scheduled','completed','cancelled','missed')
  trainer_notes text
  recording_url varchar
  created_at datetime
}

CHECK_INS {
  checkin_id int PK
  enrollment_id int FK
  client_id int FK
  submitted_at datetime
  week_number int
  client_notes text
}

PROGRESS_LOGS {
  progress_log_id int PK
  enrollment_id int FK
  client_id int FK
  logged_at datetime
  weight_kg decimal
  body_fat_percentage decimal
  chest_cm decimal
  waist_cm decimal
  hips_cm decimal
  arms_cm decimal
  thighs_cm decimal
  notes text
}

TRAINER_FEEDBACK {
  feedback_id int PK
  checkin_id int FK
  trainer_id int FK
  feedback_text text
  created_at datetime
}

WORKOUT_PLANS {
  workout_plan_id int PK
  enrollment_id int FK
  trainer_id int FK
  title varchar
  description text
  assigned_at datetime
  updated_at datetime
}

DIET_PLANS {
  diet_plan_id int PK
  enrollment_id int FK
  trainer_id int FK
  title varchar
  description text
  assigned_at datetime
  updated_at datetime
}

PAYMENTS {
  payment_id int PK
  enrollment_id int FK
  client_id int FK
  amount decimal
  currency varchar
  payment_method enum('card','upi','bank_transfer','wallet')
  payment_status enum('pending','completed','failed','refunded')
  transaction_reference varchar
  paid_at datetime
}


USERS.user_id - TRAINERS.user_id
USERS.user_id - CLIENTS.user_id

TRAINERS.trainer_id < PROGRAMS.trainer_id

CLIENTS.client_id < ENROLLMENTS.client_id
PROGRAMS.program_id < ENROLLMENTS.program_id

ENROLLMENTS.enrollment_id < SESSIONS.enrollment_id
TRAINERS.trainer_id < SESSIONS.trainer_id
CLIENTS.client_id < SESSIONS.client_id

ENROLLMENTS.enrollment_id < CHECK_INS.enrollment_id
CLIENTS.client_id < CHECK_INS.client_id

ENROLLMENTS.enrollment_id < PROGRESS_LOGS.enrollment_id
CLIENTS.client_id < PROGRESS_LOGS.client_id

CHECK_INS.checkin_id < TRAINER_FEEDBACK.checkin_id

TRAINERS.trainer_id < TRAINER_FEEDBACK.trainer_id

ENROLLMENTS.enrollment_id < WORKOUT_PLANS.enrollment_id
TRAINERS.trainer_id < WORKOUT_PLANS.trainer_id

ENROLLMENTS.enrollment_id < DIET_PLANS.enrollment_id
TRAINERS.trainer_id < DIET_PLANS.trainer_id

ENROLLMENTS.enrollment_id < PAYMENTS.enrollment_id
CLIENTS.client_id < PAYMENTS.client_id